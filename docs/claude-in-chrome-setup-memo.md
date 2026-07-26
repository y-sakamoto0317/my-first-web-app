# Claude in Chrome セットアップ記録(2026-07-25)

「Claude in Chrome が使えない」問題を解決したときの記録。
接続が切れたときは「■ 接続が切れたときの直し方」を見る。

## ■ 原因(なぜ使えなかったか)

**Windows 側に Claude Code がインストールされていなかった。**
Chrome 連携は「Windows の Claude Code ⇔ Chrome 拡張機能」が直接つながる仕組みなので、
Windows に Claude Code が無いと絶対に動かない(WSL の中の Claude Code からも接続不可)。

## ■ 環境

- OS: Windows 11(ユーザー: shint)
- Claude Code: v2.1.220(Windows ネイティブ版)
- インストール場所: `C:\Users\shint\.local\bin\claude.exe`
- アカウント: y.sakamoto0999@gmail.com(Claude Max プラン)
- Chrome 拡張「Claude」: インストール済み・有効

## ■ やったこと(解決手順)

1. PowerShell で Windows 版 Claude Code をインストール
   ```powershell
   irm https://claude.ai/install.ps1 | iex
   ```
2. PATH を登録(1回だけでOK。再インストール時も通常は不要)
   ```powershell
   [Environment]::SetEnvironmentVariable("Path", [Environment]::GetEnvironmentVariable("Path","User") + ";C:\Users\shint\.local\bin", "User")
   ```
3. PowerShell を開き直して `claude --chrome` で起動
4. `/chrome` → 「Enabled by default: Yes」に変更
5. `/exit` して `claude` で再起動 →
   **Status: Enabled / Extension: Installed(両方緑)で成功**

## ■ 接続が切れたときの直し方(よくある)

拡張機能はしばらく放置すると自動で切断される仕様(サービスワーカーのアイドル化)。
壊れたわけではないので、以下の順で復活する。

1. Claude Code で `/chrome` と入力
2. 「**Reconnect extension**」を選ぶ → だいたいこれで直る
3. 直らなければ:
   - Chrome を完全終了(全ウィンドウを閉じる)→ 開き直す
   - Claude Code も `/exit` → `claude` で再起動
   - もう一度 `/chrome` → Reconnect extension
4. それでもダメなら `chrome://extensions` で「Claude」を一度オフ→オンにしてから 3 をやり直す

### よく出るエラーと意味

| エラー表示 | 意味 | 対処 |
|---|---|---|
| Browser extension is not connected | 接続が切れた | `/chrome` → Reconnect |
| Receiving end does not exist | 拡張がアイドル化 | `/chrome` → Reconnect |
| Extension: Not detected | 拡張が無効/未検出 | chrome://extensions で有効化 → Chrome 再起動 |
| No tab available | タブ準備前に操作した | 「新しいタブを作って」と頼む |

## ■ 安全設定(銀行・決済サイトを操作させない)

サイトごとの操作許可は **Chrome 拡張機能側**で管理する(Claude Code 側の設定ではない)。

1. Chrome 右上のパズルピース🧩 → 「Claude」をクリック(ピン留めしておくと便利)
2. 拡張のパネルから設定(歯車)→ **サイト権限(Site permissions)** を開く
   - 設定ページ直リンク: https://claude.ai/chrome/permissions
3. 銀行・証券・クレジットカード・決済サイトのドメインを「**ブロック(Never allow)**」に登録
4. 全体の既定を「毎回確認(Ask every time)」にしておくと、新しいサイトでは必ず確認が入る

Claude Code 側からも `/chrome` → 「Manage permissions」で同じ設定画面に飛べる。

## ■ 参考リンク

- 公式ドキュメント: https://code.claude.com/docs/en/chrome
- 拡張のトラブルシューティング: https://support.claude.com/en/articles/12902405-claude-in-chrome-troubleshooting
