# URL
https://react-nodejs-todo-app-yuuu-288d9bf910f7.herokuapp.com/

# 修正後のコマンド
git push heroku main

# ToDoアプリでは、主に以下の機能を作成
- ToDoの一覧表示
- ToDoの追加
- ToDoの編集
- ToDoの削除
- ToDoの完了／未完了の切り替え
- ログイン
- 会員登録

# テーブルとカラム
## usersテーブル
usersテーブルは、ユーザー情報を保存するためのテーブル。ログイン機能や会員登録機能などで使用。

| カラム名 | 内容 |
| :--- | :--- |
| id（主キー） | ID |
| email | メールアドレス |
| password | パスワード |

## usersテーブル
各ユーザーのToDoを保存するためのテーブル

| カラム名 | 内容 |
| :--- | :--- |
| id（主キー） | ID |
| user_id | ユーザーのID |
| title | タイトル |
| completed | 完了済みかどうか |
| created_at | 作成日時 |
| updated_at | 更新日時 |

# 開発手順
1. React（フロントエンド）とNode.js（バックエンド）のプロジェクトをそれぞれ作成する
2. フロントエンドとバックエンドを連携し、ページにToDo一覧を表示する
3. バックエンドとデータベースを連携し、データベース上のToDo一覧を表示できるようにする
4. ToDoの追加機能を作成する
5. ToDoの編集機能を作成する
6. ToDoのチェック機能を作成し、完了／未完了を切り替えられるようにする
7. ToDoの削除機能を作成する
8. 認証機能（ログイン、会員登録）を作成する
9. ToDoとユーザーを紐づけ、ログイン済みでなければToDoのCRUD機能を使えないようにする
10. デザインを調整する

# プロジェクト作成
## Reactプロジェクト（フロントエンド）

`react-nodejs-todo-app`という名前のフォルダをPC内の任意の場所に作成

1. Node.jsのバージョン確認

vscodeで`react-nodejs-todo-app`フォルダを開きターミナルを表示して下記のコマンドを実行<br>

```
node -v
```

2. Viteを利用したプロジェクトの作成

ターミナルで下記のコマンドを実行<br>

```
npm create vite@latest frontend
```

「OK to proceed?」と聞かれたら、`y`と入力してEnterキー

フレームワークはReactを選択

言語はTypeScriptを選択

3. Reactや必要なパッケージのインストール

下記のコマンドを実行し、カレントディレクトリを`frontend`にする。

```
cd frontend
```

下記のコマンドを実行し`frontend`フォルダ内にReactに必要なパッケージをインストール

```
npm install
```

下記のコマンドを実行し、カレントディレクトリを1つ上(`react-nodejs-todo-app`)に戻す

```
cd ..
```

## Node.jsプロジェクト（バックエンド）

### **1. backendフォルダの作成**

`react-nodejs-todo-app`フォルダ直下に`backend`フォルダを作成

### **2. package.jsonファイルの作成**

`backend`フォルダ内に`package.json`ファイルを作成。

ターミナルで下記のコマンドを実行し、カレントディレクトリを`backend`にする。

```
cd backend
```

下記のコマンドを実行して`backend`フォルダ内に`package.json`ファイルを作成。

```
npm init -y
```

### **3. Expressのインストール**

下記のコマンドを実行し、`backend`フォルダ内にExpressをインストール。

```
npm install express
```

### **4. TypeScript関連のパッケージのインストール**

ターミナルで以下のコマンドを実行し、`backend`フォルダ内にTypeScript関連のパッケージをインストール

```
npm install --save-dev typescript@^5 ts-node-dev @types/node @types/express
```

| パッケージ名 | 説明 |
| :--- | :--- |
| `typescript` | TypeScriptを使うための本体パッケージ。 |
| `ts-node-dev` | TypeScriptファイルをリアルタイムで実行し、ファイルの変更を監視して自動的に再実行するツール。 |
| `@types/node` | TypeScriptでNode.jsの機能を型安全に使えるようにする型定義ファイル。 |
| `@types/express` | TypeScriptでExpressの機能を型安全に使えるようにする型定義ファイル。 |

**補足：--save-devオプションについて**

`--save-dev`は、開発中にのみ使うパッケージをインストールするためのオプション。

開発中にのみ使うパッケージは、`package.json`ファイルの `"devDependencies"`に記載される。

### **5. tsconfig.jsonファイルの作成**

TypeScriptコンパイラの設定ファイルである `tsconfig.json`ファイルを作成。

```
npx tsc --init
```

### **6. tsconfig.jsonファイルの編集**

編集が必要な理由↓

TypeScriptのバージョン5.9以降では、`tsconfig.json`ファイルに `"verbatimModuleSyntax": true`という設定が自動的に追加されるようになった。

この設定は、TypeScript側で`import/export`文を変換せず、コードをそのまま出力するというもの。

一見便利そうに見えるが、Node.jsが「CommonJS」というルールで動いている状況だと、以下のような問題が起こる。

1. TypeScriptが`import/export`文を変換せず、そのまま出力する
2. Node.jsが「この書き方は見たことがない！（ES Modules形式だ）」と判断して実行を止める
3. 結果としてエラーが発生する

つまり、TypeScriptが出力するコードと、Node.jsが処理する形式の「ずれ」が起こってしまう。

| 種類 | 概要 |使い方 |
| :--- | :--- | :--- |
| CommonJS | Node.js環境に特化したモジュールシステム。<br>標準モジュールの基本的な形式。 | ・関数`require`でインポート<br>・`module.exports`<br>オブジェクトでエクスポート |
| ES Modules | JavaScript標準のモジュールシステム。<br>Node.jsでも徐々に普及が進んでいる。 | ・`import`文でインポート<br>・`export`文でエクスポート |

#### 対策：verbatimModuleSyntaxをfalseにする

このずれを防ぐには、TypeScriptに「Node.jsが処理できる形に変換して出力してね」と伝える必要がある。

そのために、`tsconfig.json`ファイルで`"verbatimModuleSyntax": false`に変更。

