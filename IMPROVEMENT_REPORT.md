# athena-cli 改善点レポート

**作成日**: 2025-11-01
**対象バージョン**: 現在のmainブランチ
**分析対象**: Go 1.16, AWS Athena CLI tool

---

## エグゼクティブサマリー

本レポートは、athena-cliプロジェクトの包括的なコードレビューに基づく改善提案をまとめたものです。重大なバグ（コンテキストリーク、typo）から、テストカバレッジの不足、依存関係の更新まで、16の改善点を特定しました。

**重要度別の内訳**:
- 🔴 **重大**: 4件（即座の対応が必要）
- 🟡 **中**: 6件（次のマイルストーンで対応推奨）
- 🟢 **低**: 6件（時間があるときに対応）

---

## 🔴 重大な問題（Critical Issues）

### 1. コンテキストリーク (Context Leaks)

**場所**: `query.go:180`, `query.go:194`

**問題内容**:
```go
bgctx, _ := context.WithTimeout(context.Background(), time.Second*3)
```

`context.WithTimeout`で返されるcancel関数が呼ばれていません。これはGo vetでも検出されています。

**影響**:
- メモリリーク
- ゴルーチンリーク
- 長時間実行でリソース枯渇の可能性

**修正方法**:
```go
bgctx, cancel := context.WithTimeout(context.Background(), time.Second*3)
defer cancel()
```

**優先度**: 🔴 最高（即座に修正が必要）

---

### 2. 致命的なTypo: 初期化関数の命名ミス

**場所**: `get.go:15`

**問題内容**:
```go
func ini() {  // 正しくは init()
    RootCmd.AddCommand(GetCmd)
}
```

関数名が `ini()` となっており、Goの特殊関数 `init()` として認識されません。

**影響**:
- `get` コマンドが完全に機能しない
- ユーザーは実行不可能なコマンドをREADMEで案内されている
- 重大な機能不全

**修正方法**:
```go
func init() {
    RootCmd.AddCommand(GetCmd)
}
```

**優先度**: 🔴 最高（コマンドが動作しない）

---

### 3. エラーハンドリングの欠如

**場所**: `result.go:79`

**問題内容**:
```go
b, _ := json.Marshal(m)  // エラーを無視
return string(b), nil
```

**影響**:
- JSON変換失敗時に空文字列を返す
- デバッグが困難
- データ損失の可能性

**修正方法**:
```go
b, err := json.Marshal(m)
if err != nil {
    return "", fmt.Errorf("failed to marshal result: %w", err)
}
return string(b), nil
```

**優先度**: 🔴 高

---

### 4. Contextのキャンセル処理が不完全

**場所**: `session.go:37-52`

**問題内容**:
```go
to := viper.GetDuration(keyTimeout)
ctx, cancel := context.WithTimeout(context.Background(), to)
// defer cancel() がない

go func() {
    select {
    case <-ch:
        cancel()  // シグナル時のみcancel
    }
}()
```

**影響**:
- 正常終了時にcontextがキャンセルされない
- タイムアウト後もリソースが解放されない

**修正方法**:
```go
ctx, cancel := context.WithTimeout(context.Background(), to)
defer cancel()  // 必ず追加

go func() {
    select {
    case <-ch:
        cancel()
    }
}()
```

**優先度**: 🔴 高

---

## 🟡 非推奨API・依存関係の問題

### 5. 非推奨パッケージの使用 (ioutil)

**場所**:
- `query.go:8, 67`
- `get.go:5, 63`

**問題内容**:
Go 1.16以降、`io/ioutil` パッケージは非推奨です。

**修正方法**:
```go
// 変更前
import "io/ioutil"
b, err := ioutil.ReadAll(os.Stdin)

// 変更後
import "io"
b, err := io.ReadAll(os.Stdin)
```

**優先度**: 🟡 中（Go 1.23+では警告が出る可能性）

---

### 6. Goバージョンが古い

**現状**: Go 1.16
**推奨**: Go 1.21以上（できれば1.22+）

**理由**:
- セキュリティパッチ
- パフォーマンス向上
- 新機能（generics, improved error handling）
- Go 1.16はサポート終了済み

**移行時の注意点**:
- `go.mod` の `go 1.16` を更新
- 依存関係の互換性確認
- CI/CDパイプラインの更新

**優先度**: 🟡 中

---

### 7. 依存関係が大幅に古い

**主要な依存関係の更新**:

| パッケージ | 現在 | 最新（推奨） |
|-----------|------|-------------|
| aws-sdk-go-v2 | v1.3.4 | v1.30+ |
| spf13/cobra | v1.1.3 | v1.8+ |
| spf13/viper | v1.7.1 | v1.18+ |

**リスク**:
- セキュリティ脆弱性
- バグフィックスの欠如
- 新機能が使えない

**更新手順**:
```bash
go get -u github.com/aws/aws-sdk-go-v2@latest
go get -u github.com/spf13/cobra@latest
go get -u github.com/spf13/viper@latest
go mod tidy
```

**優先度**: 🟡 中

---

### 8. GitHub Actions のバージョンが古い

**場所**: `.github/workflows/ci.yaml`

**更新が必要なアクション**:
```yaml
# 変更前
- uses: actions/setup-go@v1      # → @v5
- uses: actions/checkout@v2      # → @v4
- uses: goreleaser/goreleaser-action@v1  # → @v6
```

**影響**:
- 非推奨警告
- セキュリティリスク
- 将来的に動作しなくなる可能性

**優先度**: 🟡 中

---

## 🧪 テストとコード品質

### 9. テストカバレッジが極めて低い

**現状**:
- テストファイル: 1つ（`viper_test.go` のみ）
- カバレッジ: 推定 < 5%
- 主要機能のテストなし

**テストが存在しない主要機能**:
- ✗ Query実行 (`query.go`)
- ✗ テンプレート処理 (`templ()`)
- ✗ 結果取得 (`result.go`)
- ✗ S3オブジェクト取得 (`get.go`)
- ✗ プロファイル管理 (`profile.go`)
- ✗ セッション初期化 (`session.go`)

**推奨テスト**:
```go
// query_test.go
func TestTempl(t *testing.T) {
    tests := []struct {
        name     string
        query    string
        values   string
        expected string
        wantErr  bool
    }{
        {
            name:     "simple substitution",
            query:    "SELECT * FROM {{.tableName}}",
            values:   `{"tableName":"users"}`,
            expected: "SELECT * FROM users",
            wantErr:  false,
        },
        // ... more test cases
    }
    // ...
}
```

**目標カバレッジ**: 最低60%、理想は80%以上

**優先度**: 🟡 中（品質保証のため重要）

---

### 10. パッケージ構造が平坦すぎる

**現状**: すべてのコードが `main` パッケージに配置

**問題点**:
- テストが困難
- 再利用性が低い
- 責任分離がない
- パッケージとしてインポート不可

**推奨構造**:
```
athena-cli/
├── cmd/
│   ├── root.go
│   ├── query.go
│   ├── list.go
│   └── result.go
├── internal/
│   ├── athena/
│   │   ├── client.go
│   │   └── query.go
│   ├── config/
│   │   ├── profile.go
│   │   └── viper.go
│   └── session/
│       └── session.go
├── pkg/
│   └── template/
│       └── template.go
├── main.go
└── go.mod
```

**メリット**:
- テスト可能性の向上
- 明確な責任分離
- コードの再利用
- 段階的な移行が可能

**優先度**: 🟢 低（大規模リファクタリング）

---

### 11. GoDocコメントがない

**現状**: パブリック関数・型にドキュメントコメントが欠如

**例**:
```go
// 現状
func (sess *Session) Query(query string) (string, error) {
    // ...
}

// 推奨
// Query executes an Athena query and waits for its completion.
// It returns the query result as a JSON string.
// If the query fails or times out, an error is returned.
func (sess *Session) Query(query string) (string, error) {
    // ...
}
```

**影響**:
- `go doc` で情報が表示されない
- IDEでのドキュメント表示がない
- 保守性の低下

**優先度**: 🟢 低

---

### 12. マジックナンバー・マジックストリング

**場所**: 複数箇所

**問題例**:

1. `query.go:180, 194`:
```go
context.WithTimeout(context.Background(), time.Second*3)
```

2. `query.go:202`:
```go
if s == "QUEUED" || s == "RUNNING" {
```

**修正例**:
```go
// 定数定義
const (
    queryAPITimeout = 3 * time.Second
)

type QueryExecutionState string

const (
    StateQueued    QueryExecutionState = "QUEUED"
    StateRunning   QueryExecutionState = "RUNNING"
    StateSucceeded QueryExecutionState = "SUCCEEDED"
    StateFailed    QueryExecutionState = "FAILED"
    StateCancelled QueryExecutionState = "CANCELLED"
)

// 使用箇所
if s == StateQueued || s == StateRunning {
    // ...
}
```

**優先度**: 🟢 低

---

### 13. エラー処理の一貫性がない

**問題箇所**:

1. `main.go:13-16`:
```go
if err := RootCmd.Execute(); err != nil {
    fmt.Println(err)  // fmt.Println使用
    os.Exit(-1)
}
```

2. `query.go:69`:
```go
if err != nil {
    log.Fatalf("%v", err)  // log.Fatalf使用
}
```

**推奨**: エラー処理を統一
```go
// オプション1: ライブラリとしての利用を考慮
func main() {
    if err := run(); err != nil {
        fmt.Fprintf(os.Stderr, "Error: %v\n", err)
        os.Exit(1)
    }
}

func run() error {
    return RootCmd.Execute()
}

// オプション2: cobraの標準エラーハンドリングに任せる
func main() {
    if err := RootCmd.Execute(); err != nil {
        os.Exit(1)
    }
}
```

**優先度**: 🟢 低

---

## 🚀 ビルド・デプロイ

### 14. GoReleaserの設定が不完全

**場所**: `.goreleaser.yml`

**現状**: macOS/amd64のみビルド

**問題点**:
```yaml
builds:
  - goos:
      - darwin      # macOSのみ
    goarch:
      - amd64       # x86_64のみ
```

**推奨設定**:
```yaml
builds:
  - env:
      - CGO_ENABLED=0
    goos:
      - linux
      - darwin
      - windows
    goarch:
      - amd64
      - arm64
    ignore:
      - goos: windows
        goarch: arm64
```

**メリット**:
- Linuxユーザーのサポート
- Apple Siliconのサポート
- Windowsユーザーのサポート
- クロスプラットフォーム対応

**優先度**: 🟡 中（ユーザー体験）

---

## 📝 ドキュメント

### 15. READMEの誤字

**場所**: `README.md`

| 行 | 誤 | 正 |
|----|----|----|
| 11 | query-excution | query-execution |
| 13 | exeuction-id | execution-id |

**優先度**: 🟢 低

---

### 16. 設定ファイル例の不一致

**問題内容**:
- README: `.athena-cli.yaml.templ` を参照
- 実際のファイル: `config.yaml.tmpl` と `.athena-cli.yaml.templ` が両方存在

**推奨**:
1. 1つに統一する
2. READMEとファイル名を一致させる
3. 設定ファイルの優先順位をドキュメント化

**優先度**: 🟢 低

---

## 実装ロードマップ

### Phase 1: 緊急修正（1-2日）
- [ ] 1. コンテキストリークの修正
- [ ] 2. `ini()` → `init()` の修正
- [ ] 3. エラーハンドリングの追加
- [ ] 4. Context cancelの修正

### Phase 2: 品質向上（1週間）
- [ ] 5. `ioutil` → `io` への移行
- [ ] 7. 依存関係の更新
- [ ] 8. GitHub Actionsの更新
- [ ] 9. 基本的なユニットテストの追加

### Phase 3: 長期改善（2-4週間）
- [ ] 6. Go 1.21+への移行
- [ ] 10. パッケージ構造のリファクタリング
- [ ] 14. GoReleaserのマルチプラットフォーム対応
- [ ] 11-13. コード品質の向上

### Phase 4: ドキュメント（随時）
- [ ] 15. READMEの誤字修正
- [ ] 16. 設定ファイルの整理
- [ ] GoDocコメントの追加

---

## 補足: go vetの出力

```
./query.go:180:11: the cancel function returned by context.WithTimeout should be called, not discarded, to avoid a context leak
./query.go:194:10: the cancel function returned by context.WithTimeout should be called, not discarded, to avoid a context leak
```

この警告は問題1と直接関連しており、即座の修正が必要です。

---

## 推奨される次のステップ

1. **即座に**: Phase 1の4つの重大なバグを修正
2. **今週中に**: 依存関係の更新とテストの追加
3. **来月まで**: パッケージ構造のリファクタリング検討

---

**レポート作成者**: Claude
**レビュー対象**: athena-cli (commit: 5c83050)
