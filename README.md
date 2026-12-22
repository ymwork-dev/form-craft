# form-craft

このリポジトリは、Laravelを利用したお問い合わせフォームアプリです。
要件をもとに作ったうえで、お問い合わせ送信時の自動返信メール・デモ用ログイン・デモ環境の定期リセットの追加や、配色・フォントなどのデザインの刷新を行いました。

## この構成・技術を選んだ理由

| 使ったもの | 理由 |
|---|---|
| Render（アプリの公開） | 開発で使っている Docker のまま動かせて、HTTPS も最初から使えるため。無料プランです。日本のリージョンがないため、日本に近いシンガポールを選びました。 |
| TiDB Cloud（データベース） | アプリとデータベースを別のサーバーに分けるため。MySQL と同じ書き方で使えるので、開発の MySQL からコードを変えずに使えます。最初は Aiven の MySQL を使っていましたが、2026年12月に無料プランが終わったため移しました。 |
| Docker の2段階ビルド | 画面の CSS・JavaScript は Node で作り、できたファイルだけを本番用の PHP の入れ物に移しています。本番に Node を入れないため、軽くなります。 |
| GitHub Actions（テスト） | push のたびにテストを自動で実行するため。Render はテストが通ったときだけ公開に反映する設定にしているので、テストが失敗するコードは公開されません。 |
| GitHub Actions（デモのリセット） | Render の無料プランには定期実行の機能がないため、GitHub Actions で毎日決まった時刻にリセットしています。 |
| SQLite（テスト用） | テストのたびにデータベースのサーバーを用意しなくて済み、速く実行できるため。テストの中だけで使い、開発は MySQL、本番は TiDB Cloud です。 |
| Laravel Fortify（ログイン） | 管理画面のログインを、Laravel の標準の仕組みで安全に作るため。 |

## 要件から変更・追加したこと

- **自動返信メール**：お問い合わせを送ると、入力したメールアドレスに受付完了のメールが届くようにしました。
- **デモ用ログイン**：会員登録なしで、ボタン1つで管理画面にログインできます。
- **デモ環境の定期リセット**：見た人が送ったお問い合わせを、毎日自動で初期の状態に戻します。
- **デザインの刷新**：配色・フォントを変えました。
- **スマホ対応**：スマホの幅でも崩れずに使えるようにしました。


## 環境構築

#### リポジトリをクローン

```
git clone git@github.com:ymwork-dev/form-craft.git
```

#### ディレクトリの移動

```
cd form-craft/src
```

#### .env ファイルの作成

```
cp .env.example .env
```

#### .env ファイルの修正

```
DB_CONNECTION=mysql
DB_HOST=form-craft-db
DB_PORT=3306
DB_DATABASE=form_craft_db
DB_USERNAME=root
DB_PASSWORD=password
```

#### ディレクトリの移動

```
cd ..
```

#### コンテナの起動

```
docker compose up -d
```

> **補足**
>
> docker compose up -d を実行すると、node コンテナで npm install と Vite開発サーバー（npm run dev）が自動的に実行されます。そのため、追加で npm install や npm run dev を実行する必要はありません。

#### PHPライブラリのインストール

```
docker compose exec -u 1000 php composer install
```

### キー生成

```
docker compose exec php php artisan key:generate
```

#### 権限の付与

```
docker compose exec php chmod -R 777 storage bootstrap/cache
```

#### マイグレーション・シーディングを実行

```
docker compose exec -u 1000 php php artisan migrate --seed
```

## ポートフォリオ公開用の機能

### デモ用ログイン

ログイン画面の「デモ用アカウントでログイン」ボタンから、会員登録なしで管理画面を試せます。
（デモアカウント: `demo@example.com` — メールアドレスは `app/Models/User.php` の `DEMO_EMAIL` 定数で管理）

### デモ環境の定期リセット

`demo:reset` コマンドが `migrate:fresh --seed` を実行し、データベースを初期状態へ戻します。
公開デモでは、GitHub Actions（`.github/workflows/demo-reset.yml`）で毎日 0:17（日本時間）に自動で実行し、そのあと公開ページが表示されるかを確かめています。

手動で実行する場合:

```
docker compose exec -u 1000 php php artisan demo:reset
```

## 使用技術（実行環境）

フレームワーク: Laravel 13.4.0x

言語：PHP 8.3

Webサーバー：Nginx 1.21.1

データベース：mySQL 8.0.26

## ER図

![ER図](FormCraft.drawio.png)

## URL

アプリケーション：http://localhost:8081/

メール確認 (Mailhog): http://localhost:8025/

phpMyAdmin：http://localhost:8080/




