# wind-one-segment-at-a-time

風の粒子アニメーションが「止まった1時点の風のデータの上を、粒子が1フレームに1区間ずつ進んで線を残す」仕組みを、操作しながら確かめる教材です。

Cameron Beccario さんの [earth](https://earth.nullschool.net/) について、講演「Building Earth - An Animated Map Of Global Weather」の説明と、ソースコード [cambecc/earth](https://github.com/cambecc/earth) の値をもとに再現しています。

## 見られること

- データの時刻は12:00のまま変わらず、フレーム数だけが増えること
- 粒子1個の一生（100フレーム、約4秒）を、スライダーで行き来して見られること
- 描いた線が毎フレーム0.97倍に薄れ、彗星の尾のような軌跡になること
- 粒子を1個、10個、100個、1,000個、4,760個と増やすと、軌跡の集まりが風の地図のアニメーションになっていくこと
- 開始時の年齢をすべて0にすると、約4秒ごとに線がいっせいに途切れること

## earth.js と合わせた値

| 項目 | 値 | earth.js の該当箇所 |
|---|---|---|
| フレーム間隔 | 40ミリ秒（最大25フレーム/秒） | [`FRAME_RATE`](https://github.com/cambecc/earth/blob/5f091f0c3b60aa38a996a886985bacb3673d16c3/public/libs/earth/1.0.0/earth.js#L26) |
| 粒子の寿命 | 100フレーム | [`MAX_PARTICLE_AGE`](https://github.com/cambecc/earth/blob/5f091f0c3b60aa38a996a886985bacb3673d16c3/public/libs/earth/1.0.0/earth.js#L22) |
| 開始時の年齢 | 0〜100のランダム | [564行目](https://github.com/cambecc/earth/blob/5f091f0c3b60aa38a996a886985bacb3673d16c3/public/libs/earth/1.0.0/earth.js#L564) |
| 線の薄れ方 | 毎フレーム濃さを0.97倍 | [559行目](https://github.com/cambecc/earth/blob/5f091f0c3b60aa38a996a886985bacb3673d16c3/public/libs/earth/1.0.0/earth.js#L559)、[603〜608行目](https://github.com/cambecc/earth/blob/5f091f0c3b60aa38a996a886985bacb3673d16c3/public/libs/earth/1.0.0/earth.js#L603-L608) |
| 粒子の数 | 表示幅 × 7 | [`PARTICLE_MULTIPLIER`](https://github.com/cambecc/earth/blob/5f091f0c3b60aa38a996a886985bacb3673d16c3/public/libs/earth/1.0.0/earth.js#L24) |
| 1フレームの処理 | 現在地の風のベクトルを足して移動先を求め、線を引く | [`evolve`](https://github.com/cambecc/earth/blob/5f091f0c3b60aa38a996a886985bacb3673d16c3/public/libs/earth/1.0.0/earth.js#L567-L597)、[`draw`](https://github.com/cambecc/earth/blob/5f091f0c3b60aa38a996a886985bacb3673d16c3/public/libs/earth/1.0.0/earth.js#L603-L624) |

## earth.js と違うところ

- 風の場は実際の気象データではなく、渦の形を式で作ったものです。
- 地球儀の歪みの補正は入れていません。
- 粒子の速さは見やすい値にしています（earth.js は風速 × 係数 × 地球儀の表示の高さ）。
- 線は1色です（earth.js は風速に応じて線の明るさを変えます）。
- 粒子1個のときは、動きを追いやすいように、位置を固定して年齢0から始めています。

## 使い方

`index.html` をブラウザーで開いてください。外部のライブラリは使っていません。
