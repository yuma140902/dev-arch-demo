# dev-arch-demo

[ghcr.io/yuma140902/dev-arch](https://github.com/yuma140902/docker/pkgs/container/dev-arch) コンテナの使用例。

## 開発環境

実験的に変な方法を採用している。開発用のコンテナ内で開発を行うが、devcontainer などの標準的な方法ではなく変な方法を採用している。以下に開発環境のセットアップ方法を説明する。

### 1. compose ファイルのダウンロード

まだ git clone はしない。開発環境のコンテナを立ち上げるための docker compose ファイルをダウンロードする。

```sh
# ホストの適当なディレクトリで
wget https://github.com/yuma140902/idx/raw/refs/heads/master/devenv.docker-compose.yml
```

### 2. 開発用コンテナの起動

docker compose を使って開発用コンテナを起動する。

```sh
# ホストの適当なディレクトリで
docker compose -f devenv.docker-compose.yml up -d
```

### 3. 開発用コンテナへ接続

SSH で開発用コンテナに接続する。パスワードは `developer`。

```sh
# ホストの適当なディレクトリで
ssh developer@localhost -p 2222
```

ホームディレクトリで ls すると persist と repos というディレクトリがある。repos ディレクトリは無視してもらって、persist ディレクトリで開発をしていくことになる。

開発用コンテナでは、git の設定 (`~/.config/git`)、GitHub CLI の認証情報 (`~/.config/gh`)、AWS CLI の認証情報 (`~/.aws`)、作業用のディレクトリ (`~/persist`) だけがボリュームによって永続化されている。その他のディレクトリはコンテナを再起動すると内容がリセットされる。

### 4. 開発用コンテナで git clone

開発用コンテナはまっさらな状態なので、ここではじめて git clone を行う。

```sh
# コンテナで
# [optional] GitHub CLI でログイン。git で https ではなく ssh を使う場合は不要。
gh auth login
# [optional] AWS CLI でログイン。デプロイなどをしないなら不要。
aws sso login --profile hogehoge
# Git リポジトリを ~/persist/idx にクローンする。
git clone https://github.com/yuma140902/hogehoge ~/persist/hogehoge
cd ~/persist/hogehoge
```

### 5. 完了

これで完了である。1 ～ 4 の作業は最初の一回だけ必要で、その後は必要ない。

開発用コンテナを終了するときは以下のコマンドで終了できる。

```sh
docker compose -f devenv.docker-compose.yml down
```

再び開発用コンテナを起動するには以下のコマンドで起動する。

```sh
docker compose -f devenv.docker-compose.yml up -d
```

コンテナを一度終了して再び起動したとしても、ステップ 4 でログインした際の認証情報や git clone したコードはそのまま残っているはずである。
