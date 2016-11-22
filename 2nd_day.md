2日目
=====================================
## Unityをインストール（続き）
+ ユーザー登録を行い、超長いアンケートに回答
+ 礼を言われる

## プロジェクトの作成
+ https://github.com/unity3d-jp/FirstTutorial/wiki
+ ↑こちらのサイトを参考に進めていく事にする
![image](https://cloud.githubusercontent.com/assets/9949165/20524383/b0747eac-b0fd-11e6-8dd6-eaf3376f7d22.png)
+ ↑真ん中の寂しそうなボタンからプロジェクト作成
+ プロジェクト名：Roll-a-Ball
+ 保存先ディレクトリを決定してdone
![image](https://cloud.githubusercontent.com/assets/9949165/20524518/31dd7d68-b0fe-11e6-8112-52cc5c039253.png)
+ **あああああ来ちゃった（悶）**

## 操作してみる
+ シーンの保存 assetディレクトリに***.unityというファイル名で保存される
  + シーンとは場面場面の独立した概念の事を言うらしい。よくわからないけど、やってけばわかるかな
+ レイアウト調整
  + ビューの縦横比などを参考サイトに従い調整
![image](https://cloud.githubusercontent.com/assets/9949165/20524924/44c7f186-b100-11e6-84ac-91d81e20bb10.png)
+ Sceneビュー内でのマウスの使い方を確認。この時点で少し楽しい（・∀・）

## 地面の作成
+ 地面作成のために、HierarchyからPlaneを選択
+ 大きさ調整には2パターンあり
  + Planeを並べるか
  + Planeを引き伸ばすか
  + 直感的にそうだよね。この2つだね
+ 今回は並べる方を選択
+ 4枚のPlaneを作成して位置を調整
![image](https://cloud.githubusercontent.com/assets/9949165/20525747/313eb506-b104-11e6-8401-cdc0e6cb852f.png)
+ 配置した床に着色
+ モデルに色を塗るにはこれも2パターンあり
  + テクスチャを設定する
  + モデル全体の色を設定する
  + んー？　モデル全体はわかるけど、テクスチャの設定とは…？鏡とか透明とかそういうやつ？
+ マテリアルの色をDefaultCheckerに選択して、先程作成した床にドラッグしてセット
  + 見た感じは何も変わらないけど…？(；´Д｀)　まいっか

## 壁の作成
+ CubeHierarchyを作成して、名前をwallに
  + CubeがWallに…？（・∀・）（・∀・）（・∀・）
+ 壁の色を変更
  + 赤に設定したけど、まだ作成した壁はドットくらいの大きさしかないのでよくわからない
+ 壁の配置
+ 今回はオブジェクトを引き伸ばす方法で配置するようだ
  + 引き伸ばしーの、ドラッグで配置したけどやっぱり正確な座標を入力して配置
![image](https://cloud.githubusercontent.com/assets/9949165/20526365/142fd17c-b107-11e6-8c68-3be7c3f27dda.png)
+ もう2辺の壁を作成する
+ 両端の壁を配置する2パターン（これもうパターンやな…）
  + 伸ばしたCubeのWallを90度傾ける
  + 完全に座標とrotationを設定する
+ 座標指定で正確に…
![image](https://cloud.githubusercontent.com/assets/9949165/20531264/8f1832a0-b119-11e6-8d5c-f4b1567ec48c.png)
+ ふぅ…

## オブジェクトの整理
+ HierarchyとMaterialをディレクトリを作って整理
![image](https://cloud.githubusercontent.com/assets/9949165/20532285/c9faec5c-b11c-11e6-8d8d-64efb8800d1a.png)
+ 作成したStageディレクトリを静的なオブジェクトとして配置する
  + ステージ自体は動くオブジェクトじゃないしね( ﾟДﾟ)y─┛~~
  + これは直感的に、「あ、静的だね」って理解できる