# LINE自動返信ボット

## プロジェクト概要
LINE Messaging APIを使った自動返信システム。
ユーザーからのメッセージに対して、条件に応じて自動で返信を行う。

## 技術スタック
- Node.js
- LINE Messaging API（@line/bot-sdk）
- Express（Webhookサーバー）
- デプロイ先: Railway（または Render）

## ディレクトリ構成
```
/
├── src/
│   ├── index.js        — サーバー起動・Webhookエンドポイント
│   ├── handler.js      — メッセージ受信時の処理
│   └── reply.js        — 返信ロジック（キーワード判定など）
├── .env                — 環境変数（Gitに含めない）
├── .env.example        — 環境変数のテンプレート
└── package.json
```

## 環境変数
```
LINE_CHANNEL_SECRET=        # LINEチャネルのシークレット
LINE_CHANNEL_ACCESS_TOKEN=  # 長期アクセストークン
PORT=3000
```

## よく使うコマンド
- 起動: `node src/index.js`
- ローカルでWebhookテスト: `ngrok http 3000`

## 設計方針
- キーワードと返信内容は reply.js にまとめて管理する
- Webhookの署名検証は必ず行う（セキュリティ）
- 本番のLINEチャネルへの誤送信を防ぐため、開発時はテスト用チャネルを使う
- .env は絶対にGitにコミットしない

## 注意事項
- LINE_CHANNEL_ACCESS_TOKEN と LINE_CHANNEL_SECRET は外部に漏らさない
- Webhookは HTTPS でなければLINEから呼ばれない（ngrokを使うこと）
