# 受付システム Wiki

受付管理システム（ラクネコ代替）の入口ページです。
**正本のドキュメントはリポジトリの `docs/` にあります**（コードと同じGitでバージョン管理）。本Wikiはその案内役です。

## 🛠 保守・運用（管理本部／情報システム部）
- [保守引き継ぎ資料](https://github.com/viva-eureka/reception-system/blob/main/docs/maintenance-handover.md) — 構成・環境変数・**障害対応ランブック**・アクセス移管（**まずここ**）
- [保守引き継ぎ会 スライド](https://github.com/viva-eureka/reception-system/blob/main/docs/受付システム_保守引き継ぎ.pptx)
- [経緯・意思決定記録](https://github.com/viva-eureka/reception-system/blob/main/docs/history-and-decisions.md) — なぜ今こうなっているか
- [リリースノート](https://github.com/viva-eureka/reception-system/blob/main/docs/changelog.md)

## 🚀 導入・セットアップ
- [管理者向けガイド](https://github.com/viva-eureka/reception-system/blob/main/docs/startup-guide-admin.md)
- [利用者向けガイド（カレンダー連携）](https://github.com/viva-eureka/reception-system/blob/main/docs/startup-guide-user.md)

## 📋 仕様・テスト
- [要件定義](https://github.com/viva-eureka/reception-system/blob/main/docs/requirements.md)
- [受け入れテスト結果](https://github.com/viva-eureka/reception-system/blob/main/docs/acceptance-test.md) ／ [比較表(xlsx)](https://github.com/viva-eureka/reception-system/blob/main/docs/受付システム比較表.xlsx)
- [入退館記録「メモ」列について](https://github.com/viva-eureka/reception-system/blob/main/docs/入退館記録-メモ列について.md)

## 💁 利用・サポート
- [利用シナリオ](https://github.com/viva-eureka/reception-system/blob/main/docs/user-scenarios.md)
- [ヘルプ・Q&A・Tips](https://github.com/viva-eureka/reception-system/blob/main/docs/help-qa-tips.md)

## 🗂 今後のタスク（バックログ）
[Issues 一覧](https://github.com/viva-eureka/reception-system/issues) ／ プロジェクトボードで管理

## システム概要
- フロント: Vercel + `index.html`（受付端末＆管理コンソール）
- API: Vercel Serverless Functions（`api/*.js`）
- DB: Supabase（PostgreSQL・RLS）
- 連携: Google Apps Script（カレンダー・会議室同期）／Google Chat（通知）／Google OAuth
- 本番URL: https://reception-eureka.com

---
_このWikiは案内ページです。内容の更新は原則 `docs/` 側（PR）で行い、Wikiはリンクを最新に保ってください。_
