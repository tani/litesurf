# 変更履歴

## 0.0.4

- 0.0.3 に取り込んだ Kitesurf の更新内容を、以下に記録しました。Kitesurf の使用リビジョンは引き続き `0051d130696e566641f497b4b28fef4b2c3d8451` です。

## 0.0.3

Kitesurf を `235111c6fe10f2d63f3476bf5e3d19b4c7089415` から `0051d130696e566641f497b4b28fef4b2c3d8451` に更新しました。以下は上流の主な変更です。

- **描画とレイアウト** — Blitz を `0.3.0-beta.5` に更新しました。CSS の `filter` と `backdrop-filter` の描画に対応し、テーブル、グリッド、変形後のスクロール範囲、レスポンシブ画像（`srcset`、`sizes`、`picture`）の処理を改善しました。
- **DOM と入力** — Custom Elements の登録時や HTML 挿入時のアップグレード、Shadow DOM 内の処理、`adoptedStyleSheets` の適用順を改善しました。フォームの編集イベントと Enter キーでの送信、`select` のキー操作、`AbortSignal` によるイベントリスナーの解除も更新しました。
- **ナビゲーションとストレージ** — レンダリングをブロックするスタイルシートの先行取得と並行処理を追加しました。同じブラウザーコンテキスト内のページ間で `localStorage` を同期し、`sessionStorage` をタブとオリジンごとに維持します。履歴移動時のスクロール復元と、Playwright の `storageState` を取り込む CDP コマンド `Kitesurf.setStorageState` も追加されました。
- **フォントと PDF** — 日本語・繁体字中国語・韓国語向けのフォントを追加し、`FontFace` と `document.fonts.load()` の処理を改善しました。PDF のテキストレイヤーには、グリフの整形に使った元の文字列が反映されます。
- **実行時の負荷と互換性** — DOM、スタイル、レイアウト、描画で保持するメモリや割り当てを削減しました。Kitesurf 上流の workerd を `1.20261123.1` に更新し、Web Platform Tests と Playwright・Puppeteer の期待値も更新しました。

[上流のコミット差分](https://github.com/cloudflare/kitesurf/compare/235111c6fe10f2d63f3476bf5e3d19b4c7089415...0051d130696e566641f497b4b28fef4b2c3d8451)
