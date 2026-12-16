# コンテナビルドのキャッシュ

コンテナのビルドには GitHub Actions キャッシュを使用します．`.github/workflows/container.yml` の `cache-from: type=gha` でキャッシュを読み込み，`cache-to: type=gha,mode=max` で書き出します．amd64 と arm64 はそれぞれネイティブのランナーで並列にビルドし，キャッシュもアーキテクチャごとに分けます．main への反映後は両方のイメージをまとめて GHCR の `latest` として公開します．

Dockerfile の命令や入力が変わらなければ，後続のビルドでレイヤーを再利用できます．`package.json` や `package-lock.json` の変更時も，その前にある TeX Live のインストールが再利用できる構成です．

## 実行タイミングと更新

コンテナの自動ビルドは Dockerfile，`package.json`，`package-lock.json`，コンテナビルド用ワークフローの変更時に実行します．Actions から手動実行もできます．TeX ファイルのみの変更ではコンテナを再ビルドしません．

初回ビルドやキャッシュが削除された後は TeX Live のダウンロードとインストールに時間がかかります．キャッシュの保存容量には上限があり，両アーキテクチャの大きなキャッシュが競合すると再ビルドが必要になる場合があります．

キャッシュが有効な場合，Dockerfile の `apt-get update` や NodeSource のインストール処理も再実行されません．パッケージの更新を取り込むには，対象の工程が再実行されるようにする必要があります．手動実行するだけではキャッシュは無効になりません．

## 検証結果

[キャッシュ実験](https://github.com/tcu-mikawalab/TeX-templates/actions/runs/49102693540)では，別々の builder を使って同じ Dockerfile をビルドしました．初回のビルドとキャッシュ書き出しは約14分36秒で，2回目は全ビルド工程が `CACHED` と表示されました．2回目はイメージを書き出していないため，所要時間を配布込みのビルドとは直接比較できません．

[main ブランチのビルド](https://github.com/tcu-mikawalab/TeX-templates/actions/runs/49103500032)でもキャッシュの再利用を確認しました．この実行ではイメージの出力と GHCR への公開を含むビルドステップに約3分かかりました．これらは検証時の測定値であり，変更内容やキャッシュの状態により変わります．
