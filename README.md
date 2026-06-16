# task-crud-practice

## 概要

COACHTECH 教材 Tutorial 11-2「タスク管理APIのCRUD実装」で作成した成果物です。

## 使用技術

- PHP 8.x
- Laravel 10.x
- REST API（CRUD）
- API Resources、FormRequest（バリデーション）

## 学んだこと

- postでバリデーションエラー（422）が返るようにPOSTMANにリクエストを送ったが、200OKが出た。ヘッダーに、「Accept applicaion/json」を登録することで解決した。
- TaskResourceを作成することで、レスポンスの内容を整形することができる。

## 動作確認

Postmanで下記挙動を確認した。

- GET /api/tasksでタスク一覧が取得できる（200）
- POST /api/tasksでタスクを作成できる（201）
- GET /api/tasks/{id}でタスク詳細が取得できる（200）
- PUT /api/tasks/{id}でタスクを更新できる（200）
- DELETE /api/tasks/{id}でタスクを削除できる（204）
- バリデーションエラー時に422が返る
- 存在しないタスクにアクセスすると404が返る
