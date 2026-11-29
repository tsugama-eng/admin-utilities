# Browser Table Joiner (bjoin)

A lightweight, **client-side** browser tool for joining multiple TSV/CSV tables on flexible key columns, with real-time key normalization and streaming support for large datasets.

* **Live Demo (GitHub Pages):** `https://tsugama-eng.github.io/admin-utilities/bjoin/`

---

### Overview
**Flexible Table Joiner (`bjoin`)** merges two or more delimited text files (TSV/CSV) horizontally in a single step directly within your web browser. Built with zero external dependencies in a single HTML file, all data processing is performed locally in browser memory—making it completely safe for confidential or unpublished research data (such as RNA-Seq differential expression tables, gene annotations, and variant lists).

### Key Features
* **Client-Side:** No data is sent to any server. You can also download `index.html` and run it locally without an internet connection.
* **Multi-File Horizontal Join (2+ Files):** Supports `Outer Join` (union), `Inner Join` (intersection), and `Left Join` (based on the 1st file).
* **Flexible Key & Value Column Selection:** Choose any column as the join key and select multiple value columns per file.
* **Batch Configuration ("Apply #1 Settings to All"):** Configure the key column, key transformation rules, and target value columns on the first file, then propagate those settings across all remaining files with a single click. Collapsible file cards keep the workspace clean even with 20+ files.
* **Real-Time Key Normalization:** Strip/add prefixes or suffixes, apply regular expression replacements (e.g., removing transcript version suffixes like `\.[0-9]+$`), and normalize letter case with instant live preview.
* **Duplicate Key Handling:** Choose how duplicate keys within the same file are resolved (`Keep First`, `Keep Last`, or `Concatenate with ';'`).
* **Low-Memory Streaming Engine:** Reads files via Web Streams (`file.stream()`) and builds outputs in `Blob` chunks, allowing smooth merging of dozens of multi-megabyte tables without running out of memory.

### Quick Start
1. Open the GitHub Pages URL (or open `index.html` directly in any modern browser).
2. Drag and drop **2 or more** TSV/CSV files into the drop zone.
3. For **File #1**, select the **Key Column**, configure any **Key Transform** rules if needed, and check the **Value Columns** you want to output.
4. *(Optional)* Click **Apply #1 Settings to All** if your files share the same structure.
5. Choose the **Join Type** (`Outer`, `Inner`, or `Left`), missing value placeholder (e.g., `NA`), and output format (`TSV` or `CSV`).
6. Click **Run Join & Preview**, verify the first 20 rows, and click **Download Result**.

### Use Case Example (Bioinformatics)
* Merging 15–20 DESeq2 output CSVs across multiple stress conditions by selecting `gene_id` as the key and `log2FoldChange` (and/or `padj`) as the value column.
* Joining ranked gene expression tables with SNP/annotation tables where transcript IDs (e.g., `Gene01.1`) need suffix stripping (`\.[0-9]+$`) to match gene-level IDs (`Gene01`).

---

### 概要
**Flexible Table Joiner (`bjoin`)** は、複数の TSV / CSV ファイルを任意のキー列で横方向に結合（JOIN）できる、**ローカル動作**のブラウザツールです。外部ライブラリを使わず単一の HTML ファイルで構成されており、すべての処理がブラウザ内のメモリ上で完結します。未公開の研究データ（RNA-Seq の発現変動解析結果、遺伝子アノテーション表、SNP リストなど）も外部サーバーに送信することなく結合できます。

### 主な機能
* **完全クライアントサイド＆オフライン対応:** データが外部に送信されることはありません。`index.html` を手元に保存すれば、ネット環境がない場所でもダブルクリックで起動して使えます。
* **複数ファイル（2個以上）の一括横結合:** `Outer Join`（和集合）、`Inner Join`（積集合）、`Left Join`（1番目のファイルを基準）に対応しています。
* **柔軟なキー列・値（Value）列の指定:** ファイルごとに任意の列を結合キーとして指定し、出力したい値列を複数選択できます。
* **設定の一括適用と折りたたみ UI:** 1番目のファイル（`#1`）で設定した「キー列・キー加工ルール・出力列」をワンクリックで全ファイルに適用できます。多数のファイルに対応するため2番目以降のファイルカードは折りたたまれます。
* **リアルタイムプレビュー付きのキー加工:** Prefix / Suffix の削除・追加、正規表現による置換（例：`\.[0-9]+$` で転写産物のバージョン番号 `.1` を削除）、大文字・小文字の統一を、変換結果のプレビューを見ながら設定できます。
* **重複キーの処理選択:** 同一ファイル内に重複するキーが存在する場合の挙動（最初の行を採用 / 最後の行を採用 / `;` で連結）を選択できます。
* **省メモリ・ストリーミング処理:** `file.stream()` によるストリーム読み込みとチャンク単位の `Blob` 生成により、十数MB規模のファイルが数十個ある場合でもブラウザのメモリ不足（OOM）を防ぎながら結合します。

### 基本的な使い方
1. GitHub Pages の URL を開く（またはダウンロードした `index.html` をブラウザで開く）。
2. 結合したい TSV / CSV ファイルを **2つ以上** まとめてドラッグ＆ドロップします。
3. **#1（1番目のファイル）** で、**キー列**、必要に応じた**キー加工ルール**、出力したい**値（Value）列**を選択します。
4. （全ファイルで列構成が同じ場合）上部の **「#1の設定を全ファイルに適用」** をクリックします。
5. **結合方式**（`Outer` / `Inner` / `Left`）、欠損値の埋め文字（`NA` 等）、出力形式（`TSV` / `CSV`）を指定します。
6. **「結合を実行してプレビュー」** を押して先頭20行を確認し、**「結果をダウンロード」** で保存します。

### 活用例（バイオインフォマティクス）
* 複数の実験条件・BioProject から得られた 複数個の DESeq2 結果（CSV）を読み込み、遺伝子 ID をキーにして `log2FoldChange`（および `padj`）の列だけを一括結合する。
* 発現解析の遺伝子リスト（遺伝子ID：`Gene01`）と、転写産物単位のアノテーション・SNP表（転写産物ID：`Gene01.1`）を、正規表現置換（`\.[0-9]+$`）で ID を揃えながら `Left Join` で統合する。

---

## License
MIT License
