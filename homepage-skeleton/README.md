# 個人ホームページ（GitHub Pages + Jekyll / Dinky テーマ）

## 公開手順
1. GitHub で新しいリポジトリを作る。
   - 名前を `<ユーザー名>.github.io` にすると URL は `https://<ユーザー名>.github.io/`。
   - 別の名前（例 `homepage`）にした場合は `_config.yml` の `baseurl` を `"/homepage"` にする。
2. このフォルダの中身をすべてリポジトリに push する。
3. リポジトリの Settings → Pages → Build and deployment で
   Source を「Deploy from a branch」、Branch を `main` / `(root)` にして Save。
4. 1〜2分後に公開される。

## 構成
| ファイル | 内容 |
|---|---|
| `index.md`, `en/index.md` | ホーム（News・プロフィール・研究テーマ・アクセス） |
| `cv.md`, `papers.md`, `talks.md`, `links.md`, `others.md` | 日本語の各ページ（`en/` 以下が英語版） |
| `_includes/nav-ja.html`, `nav-en.html` | 上部メニュー。ページを増やすときはここに1行足す |
| `_includes/head-custom.html` | MathJax の読み込みとメニューの見た目 |
| `assets/img/photo.jpg` | プロフィール写真（仮の灰色画像。差し替える） |
| `assets/pdf/` | PDF 置き場 |

## 数式
`$$\mathrm{Aut}(\mathbb{C}^n)$$` のように `$$ ... $$` で囲む。文中でも `$$` を使う
（kramdown が自動で MathJax 用に変換する。`$ ... $` 一つだと下線などと衝突しやすい）。

## 手元で確認したいとき（任意）
```
gem install bundler jekyll jekyll-theme-dinky
jekyll serve
```
→ http://localhost:4000 で表示。
