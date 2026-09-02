# yut0takagi/homebrew-tap

[skillam](https://github.com/yut0takagi/skillam) の Homebrew tap。
Claude Code の設定を IAM のロールのように管理するローカルツール。

```bash
brew tap yut0takagi/tap
brew trust --cask yut0takagi/tap/skillam
brew install --cask skillam
```

macOS Ventura 以降。Apple Silicon と Intel の両方に対応している。

`brew trust` を省くと `Refusing to load cask ... from untrusted tap` で
止まる。Homebrew は公式以外の tap の Cask を、明示的に信頼するまで
読み込まない。

## このリポジトリの位置づけ

`Casks/skillam.rb` は**コピーされたもの**で、正本は skillam 本体の
`packaging/homebrew/skillam.rb` にある。Cask への変更はそちらに入れて、
リリースのたびにここへ反映する。手順とアンインストール時の挙動は
[skillam](https://github.com/yut0takagi/skillam) 側の
`packaging/homebrew/README.md` にまとめてある。

このリポジトリを直接編集すると、次のリリースで上書きされる。
