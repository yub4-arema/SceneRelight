# Scene Relight (obs-scene-relight)

配信画面で、前景（立ち絵・アバター）を背景の色味や光に自動でなじませる OBS Studio 用フィルタープラグインです。
背景ソースを指定するだけで、前景がその場に立っているように自然になじみ、背景が動いても毎フレーム追従します。

バージョン 1.0.0 までは「OBS Harmonizer (obs-harmonizer)」という名称で公開していました。1.0.0 から移行する場合は、下記の「[1.0.0 からの入れ替え](#100-からの入れ替え)」をご確認ください。

*English: OBS filters that automatically match a foreground (avatar / character art) to a background source — the scene's light color and brightness, shade, light from bright sources in the background (street lamps, windows, signs) and rim light — plus a finishing filter (halftone, grain, light leak). GPU only, no CPU readback. GPL-2.0-or-later.*

## できること

### 1. 背景になじませる (Scene Relight)

| 項目 | 内容 |
| --- | --- |
| 光の色を乗せる | 背景の環境光に合わせて前景の色味を調整します。夕焼けの前では白がクリーム色に、夜では青みがかります。 |
| 明るさを合わせる | 夜などの暗い場面に合わせて前景を暗くします。 |
| コントラストの追従 | 前景の明暗の幅を背景に寄せます（初期値は `0`）。 |
| 暗部に色を乗せる | 黒い服や髪などの暗い部分に、背景の暗部の色（夜なら青など）をうっすら乗せます。 |
| 自動陰影 | 前景の背後にある背景の色や明るさを読み取ります。周囲より暗い場所（木陰など）の前では影が落ち、はっきり明るい場所（街灯・窓・看板・灯籠など）は光源とみなして、その光源の色で前景の向き合う面と縁を照らします。 |
| 光の表現 | 背景が周囲より明るい部分に接する輪郭を、その場の光の色で光らせます（ライトラップ）。光源側だけに絞ることもできます。 |
| 手置きの光と影 | 直線（片側を明るく／暗く）または円（スポット）の光や影を、位置・向き・ぼかし・強さで配置できます。強さをマイナスにすると影になります（最大 2 つまで設置可能）。 |
| 時間方向のなめらかさ | 背景が動いたときのちらつきを抑えます。 |

前景と背景が同じシーンにある場合、シーン内の配置（位置・拡大率・回転）を自動で読み取ります。

### 2. 仕上げ：網点・グレイン・光漏れ (Scene Relight)

前景と背景にまとめて適用することで、同じカメラで撮影したような統一感を加えます。

| 項目 | 内容 |
| --- | --- |
| 網点 | 暗い部分や画面の周辺ほど濃く入る網点表現を加えます。 |
| グレイン | フィルム粒子のような質感を加えます。フレームごとに動かすこともできます。 |
| 光漏れ | 画面内で最も明るい領域の外側から光が差し込む表現を加えます。位置と色は自動・手動のどちらも選べます。 |
| 周辺減光 | 画面の四隅を暗く落とすビネット効果を加えます。 |

## 使い方

1. 背景（画像・動画・シーンなど）と前景（立ち絵・アバター）を同じシーンに配置します。
2. 前景ソースにフィルター「**背景になじませる (Scene Relight)**」を追加し、「背景ソース」で対象の背景を選択します。
3. 必要に応じて、シーン（またはグループ）にフィルター「**仕上げ：網点・グレイン・光漏れ (Scene Relight)**」を追加します。

## 仕組みと負荷

すべての処理を GPU 上で完結させており、CPU への読み戻しは発生しません。前景 1 枚あたりの 1 フレームの処理フローは次のとおりです。

```text
背景ソース ─ 256x144 に描画 ─ 32x18 のブロック平均 ┬ 統計 6x1（平均色・ハイライト色・暗部の色・明るさの分布・その場の白と黒）
                                                ├ ぼかし ─ 環境光マップ 32x18
                                                └ 明るい所だけ残してぼかし ─ 光源マップ 32x18
前景（フィルターの入力）─ 32x32 ─ 統計 1x1
本体：前景の各画素で、統計と「背後の環境光マップ・光源マップ」を参照し、色・陰影・光源の光・縁の光・手置きの光を計算
```

統計情報と 2 つのマップは前フレームとの指数平滑を掛けており、映像変化時のちらつきを抑えます。

シェーダーと同じ計算式を用いた NumPy による参照実装が `tools/reference.py` にあります。見た目の確認や検証にご活用ください。

```bash
python3 tools/reference.py --bg 背景.jpg --fg 立ち絵.png --out out.png --compare --finish
```

## インストール

[Releases](https://github.com/yub4-arema/SceneRelight/releases) から zip ファイルをダウンロードします。現在の配布は **Windows 版のみ** です（macOS / Linux 版は動作検証ができていないため配布していません）。
配置先は OBS 公式の[プラグインガイド](https://obsproject.com/kb/plugins-guide)に準拠しています。

- **Windows**: zip を展開し、中の `obs-scene-relight` フォルダを `C:\ProgramData\obs-studio\plugins` に配置します。

> **Windows での配置先に関する注意**
> `C:\ProgramData\obs-studio\plugins` は、OBS 本体のインストール先（`C:\Program Files\obs-studio`）とは別のフォルダです。`ProgramData` は初期状態では隠しフォルダになっており、`obs-studio\plugins` も最初は存在しないため、必要に応じてフォルダを作成してください。

配置後に OBS Studio を再起動すると、フィルター一覧に追加されます。

### 1.0.0 からの入れ替え

バージョン 1.1.0 でプラグイン名とファイル名を変更しました。**先に 1.0.0（obs-harmonizer）を削除してから**新しいバージョンを導入してください。両方が残っていると、同じフィルターが重複登録され、片方が正しく読み込まれなくなります。

- **Windows**: `C:\ProgramData\obs-studio\plugins` 内の `obs-harmonizer` フォルダを削除します。
- **macOS**: `/Library/Application Support/obs-studio/plugins/obs-harmonizer.plugin` を削除します。
- **Linux**: `sudo apt remove obs-harmonizer` を実行します。

フィルターの内部 ID は変更していないため、1.0.0 で作成したシーンのフィルター設定はそのまま引き継がれます。

## 変更履歴

変更の詳細は [CHANGELOG.md](CHANGELOG.md) をご覧ください。

## ライセンス

GPL-2.0-or-later（詳細は [LICENSE](LICENSE) を参照）。ビルド設定およびワークフローは obs-plugintemplate（GPL-2.0）に基づいています。
