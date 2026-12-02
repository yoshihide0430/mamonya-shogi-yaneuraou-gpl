# まも将棋で使うやねうら王

このリポジトリは、まも将棋に同梱するやねうら王バイナリの対応ソースと、Android向け再ビルド手順だけを置く。Flutterの画面、まもにゃの素材、対局画像、アドバイス文は含めない。

## 上流

- https://github.com/yaneurao/YaneuraOu
- コミット `c1b80eaa09fe13d5f12b1599d1ae4d53c224de30`
- ライセンス: GNU GPL-3.0（`LICENSE`）

対応ソースは `third_party/YaneuraOu` に同梱してある。`SOURCE_COMMIT.txt` が上流コミットで、`patches/android-pthread.patch` は適用済みである。ビルドスクリプトはこのツリーだけを使い、上流から clone しない。

## 再ビルド

```powershell
powershell -ExecutionPolicy Bypass -File tools\build_android.ps1
```

成果物は `out/libyaneuraou.so`。評価関数 `nn.bin` はこのリポジトリに置かない。入手とライセンスの状態は `EVAL_FUNCTION.md`。

ビルド定義の詳細は `BUILD.md`。対応ソースをどこへ残すかは `CORRESPONDING_SOURCE.md`。

## 現行実装の確認先
まも将棋のアプリ本体とは別の対応ソース公開用リポジトリ。変更時は上流コミット、パッチ、GPL-3.0、再ビルド、バイナリ同一性を確認し、アプリ固有素材や秘密情報を含めない。
今回のREADME整備ではビルド・実機・本番状態は未検証。

## GitHub起点のAI共同開発（既存ルールの補足）
ChatGPT・Codex・Cursorは対象リポジトリと承認済みベースブランチを確認し、既存のAGENTS.md・固有規則を優先する。
1. ローカルのgit status・remoteを確認し、git fetch。なければ正しいURLからclone。
2. 未コミット・未追跡・未push変更や分岐を保護。Windowsの既存開発フォルダは実パスを確認し、クリーンな作業コピーのみ承認済みブランチへfast-forward同期する。
3. 専用ブランチで実装・ビルド・テスト・必要な実機検証を行い、commit・push・PRで共有。
4. コミットID・検証結果・未確認事項・UI変更時の画像/動画を報告。認証情報・署名鍵・個人データはコミットしない。
5. 強制上書き・無断のmainマージ・本番公開は行わない。未検証のコードは完成扱いしない。この記載は本番操作・権限変更の承認ではない。
