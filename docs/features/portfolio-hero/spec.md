# トップページのプロフィール

2026-12-18 JST 確認。対象は [Web トップ](https://takahiro-saeki.tech/) で、ログイン不要。iOS・Android ネイティブ版は対象外。関連チケット・PR なし。

## 表示と操作

GlyphRain は文字が流れる背景だけを WebGL で描く。写真・自己紹介・GitHub と Contact のリンクは通常の HTML で前面に置く。ブラウザが drawElementImage を実装していても写真を canvas に移さない。WebGL が使えない場合も本文とリンクは残す。

## 実装と確認

基準 07f6aeb、codex/portrait-fix の GlyphRain.tsx 変更。lint、型検査、静的ビルド成功。Chromium で幅 390・1024・1440px の写真、背景の時間変化、Contact の操作可否を確認。実機未検証。
Web 本番は main への反映後に [Pages 配信履歴](https://github.com/takahiro-saeki/my-portfolio-2021/actions/workflows/deploy.yml) で該当コミットの成功を確認する。Plane は対応プロジェクト未特定のため[投稿案](plane-draft.html)のみ。

2026-12-18 macOS / Chromium 自動テスト、ローカル本番ビルド、上記変更版。写真と背景を分離したトップページ。

![PC 幅 1440px](assets/desktop.png)
![モバイル幅 390px](assets/mobile.png)
