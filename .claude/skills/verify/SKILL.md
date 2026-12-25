---
name: verify
description: FeelFreeFlying（Unity 6000.3.21f1、PLATEAU都市データ）の変更を、実装後に確かめる手順。不変条件の差分確認と、run-unity.ps1経由のバッチ実行（パイプライン・ビルド）の確かめ方を示し、失敗項目だけを報告する。コードを変えたあと、commitやpushの前、「確認して」「検証して」と言われたときに使う。
---

# verify — FeelFreeFlyingの変更が本当に動くかを確かめる

「書いた」ではなく「動いた」を確かめる。失敗した項目だけを、出力つきで報告する。

**Unityを起動する検証は、この手順の作成時には走らせていない（未実測）。** 手順はdocsの記載から転記したもの。

## 0. 守ること（Unity共通）

- **Unityは同時に1つだけ。** `~/AIFiles/scripts/run-unity.ps1`から起動する（`heavy_lock.py`の共有ロックを取る）。
  **`Unity.exe`を直接叩かない。`Get-Process Unity`で数えない**（隣のリポジトリのUnityを数える／巻き込む）。
  いま何が動いているかは`~/AIFiles/scripts/run-unity.ps1 -Status`（プロジェクト単位で出る）
- **ロックの外で起動されたUnity（GUIのEditor等）が居ると、落とさずに終了コード75で中止する。** 無理に落とさない
- `-UnityArgs`は配列で渡す（`--`はPowerShellが食べる）。`powershell -File`経由では配列が渡らないのでPowerShellから直接呼ぶ。
  `-projectPath`はスクリプトが付けるので`-UnityArgs`に入れない
- **結果のxmlを読む前に、更新時刻がこの実行のものか確かめる**（`-ExpectOutput`を付ける。前回の結果を今回の結果として読む事故が実際にあった）。
  出力先は実行ごとに変える（固定名にしない）
- ロック待ちは既定4時間で、超えると終了コード75。保持者は`python ~/AIFiles/scripts/heavy_lock.py status`で見られる
- 根拠: `~/AIFiles/CLAUDE.md`§10、`~/AIFiles/docs/unity-batch-runs.md`

## 1. Unity不要の確認（先に）

不変条件（`CLAUDE.md`）を差分に当てて目で確認する。

- 「まず全部読み込んで後で最適化する」になっていないか（カリング・LOD・ストリーミング前提）
- 都市データの取り込みに**Editor上の手作業**が要る構造になっていないか（コマンド一発で再現できること）
- 航空力学（失速・迎え角等）を持ち込んでいないか／実在建築物の名称・ロゴ・看板を出していないか
- **PLATEAUの出典表示を外していないか**（CC BY 4.0の利用条件そのもの。公開前必須・未実装、`docs/HANDOFF.md` §4）
- 見どころ・コース・依頼を手で置いていないか（建物属性と地形からの計算で決める）
- **PLATEAU生データ（CityGML等）・生成物（`Assets/Scenes/Tiles/`・`TilesFar/`・`Data/Plateau/`）をcommitしていないか**（git管理外）

## 2. テスト

**このリポジトリには、docsにも`Assets/`にも自動テスト（EditMode/PlayMode）の記載・実体が見当たらない**（未記載・根拠なし）。
検証は、`docs/HANDOFF.md` §2にあるバッチ実行（`-executeMethod`）の成否と、そのログ・生成物で行う。

- コンパイル確認だけの専用手順は、docsに無い。`-batchmode -quit -logFile <ログ>`で起動して`error CS`を探す、
  というやり方はStoneKnightsの`HANDOFF.md`にあるもので、**FeelFreeFlyingに転用するのは未検証**
- **`-quit`を付けるのはビルドだけ。** 取り込み系は非同期なので、付けると途中で終了する

## 3. 変更の種類ごと（`docs/HANDOFF.md` §2）

`$R = ~\AIFiles\scripts\run-unity.ps1`、`$P = ~\AIFiles\FeelFreeFlying`、`$G`は9タイルのグリッドID（`HANDOFF.md`に値あり）。

| 変えたもの | 確かめ方（`-executeMethod`） | 目安の時間 |
|---|---|---|
| 近景タイルの取り込み | `FeelFreeFlying.EditorTools.M2TilePipeline.BuildTiles`（`-ffm2tiles-grid $G`） | 9枚で約60分 |
| ランドマークの実写 | `FeelFreeFlying.EditorTools.M2Landmarks.Apply`（`-fflandmarks 40`） | 約40分 |
| 遠景タイル | `FeelFreeFlying.EditorTools.M2FarTiles.Build` | 9枚で約15分 |
| 見どころの抽出 | `FeelFreeFlying.EditorTools.M3SpotExtract.Build`（`-quit`付き） | 約5分 |
| 試遊ビルド | `FeelFreeFlying.EditorTools.M2StreamingBuild.BuildWindows64`（`-quit`付き） | — |

- 長いので、`~/AIFiles/CLAUDE.md`§9の「長い待ち」の型（`run_in_background`＋完了を拾うウォッチャー）で待つ
- **fpsは機械が空いているときにまとめて1回、同じセッションで連続して測る**（別の日の数字を並べない）。
  測る前に重いプロセス（Androidエミュレータ・Flutter等）が動いていないか確かめる。同条件でも±10%ばらつく
- 生成物は**ディスクで測る**（バッチモードでは`umbraDataSize`が0を返す）
- 見どころ・遠景の見た目・飛びの手触りは**飛んで判断するしかない。** ユーザーへ依頼する（M3の合否そのもの）

## 4. 報告

- 通ったものは1行（実行したメソッドと結果。例「M3SpotExtract 実行・見どころ30個」）
- 落ちたものは**メソッド名・ログの該当部分**を付ける
- 走らせていないものは「走らせていない」と書く（Unity系は、この手順書の作成時点では未実測）
- commitは`git add`で対象を明示列挙
