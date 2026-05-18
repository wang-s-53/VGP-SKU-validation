# VGP SKU Validation — QKPI Active Filter

QKPIファイル（店頭棚割データ）から **廃番SKU を除去** し、ACTIVEな商品だけを残して出力するツールです。

---

## やること（概要）

1. マスタ（`products-data-external`）から現在販売中（ACTIVE）の商品コード一覧を取得
2. 各カテゴリの QKPI Excel ファイルを開く
3. 各シート（Blocking / Signpost / GoldenZone / Adjacency）の EAN 列から、ACTIVE でないコードを除去
4. ProductGroups シートを自動生成（重複は削除）
5. 整形済みの Excel を `output-data/` に出力
6. 入力と出力の整合性を自動チェック（Validation）

---

## フォルダ構成

```
VGP-SKU-validation/
├── README.md              ← このファイル
├── notebooks/
│   └── qkpi_batch_filter.ipynb   ← メインの処理ノートブック
├── Input-data/
│   ├── products-data-external - 260420.xlsx   ← 商品マスタ
│   ├── 26S_QKPI_AIR.xlsx       ← QKPI入力ファイル（カテゴリ別）
│   ├── 26S_QKPI_Baby.xlsx
│   ├── 26S_QKPI_Dish.xlsx
│   ├── 26S_QKPI_Fabric.xlsx
│   ├── 26S_QKPI_Femi.xlsx
│   ├── 26S_QKPI_Hair.xlsx
│   ├── 26S_QKPI_Oral.xlsx
│   └── 26S_QKPI_Shave.xlsx
├── output-data/
│   └── *_filtered.xlsx           ← 処理結果（カテゴリ別）
└── for-validation/
    └── *_v*.xlsx                  ← 手動作成の正解ファイル（比較用）
```

---

## 使い方

### 必要なもの
- Python 3.x
- pandas, openpyxl

### 実行手順

1. `notebooks/qkpi_batch_filter.ipynb` を開く
2. **Run All** で全セルを上から順に実行
3. `output-data/` に `*_filtered.xlsx` が生成される
4. 最後のセルで Validation 結果が表示される（全部 `[OK]` なら成功）

---

## ノートブックの構成（6セル）

| Cell | 内容 | 説明 |
|------|------|------|
| 1 | 説明 | ノートブックの概要（マークダウン） |
| 2 | データ準備 | マスタ読込 → ACTIVE SKU 一覧を取得、QKPI ファイルを検索 |
| 3 | 便利関数 | EAN フィルタ、カラム検索、値補正 等のヘルパー関数を定義 |
| 4 | メイン処理 | `process_qkpi()` を定義。1ファイルの全処理を担当 |
| 5 | 実行 & 出力 | 全カテゴリを for ループで処理し、Excel に書き出す |
| 6 | Validation | 行数一致・グループ名欠落なし・重複なし をチェック |

---

## Validation チェック内容

| チェック | 合格条件 |
|----------|----------|
| 行数一致 | 各シートの入力行数と出力行数が同じ（EAN の中身だけ変わり、行は消えない） |
| グループ名 | 元ファイルにあった全グループ名が ProductGroups に含まれている |
| 重複なし | ProductGroups に（グループ名 + EAN）が完全一致する行がない |

---

## 用語

| 用語 | 意味 |
|------|------|
| EAN / JAN | 商品バーコード番号 |
| ACTIVE | 現在販売中（廃番でない）の商品 |
| QKPI | 店頭 KPI 管理ファイル。棚の配置ルールを定義 |
| Blocking | 棚のブロック（陳列面積）のルール |
| Signpost | 棚でのサインポスト（目印商品）のルール |
| GoldenZone | 棚のゴールデンゾーン（目線の高さ）のルール |
| Adjacency | 隣接配置のルール |
| ProductGroups | 上記シートから抽出した商品グループの一覧 |
