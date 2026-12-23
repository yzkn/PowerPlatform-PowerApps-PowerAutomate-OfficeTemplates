# PowerPlatform-PowerApps-PowerAutomate-OfficeTemplates

Office ファイルのひな形に、入力した内容を差し込む Power Automate のフローです。差し込んだ書類を PDF に変換し、実行した人にメールで送信します。

| フロー | 入力 | 作成する書類 |
| :--- | :--- | :--- |
| `WordTemplate` | 件名、宛名、本文 | 件名、宛名、本文を差し込んだ文書 |
| `ExcelTemplate` | 件名、明細 | 明細と、小計、消費税、合計を記載した表 |

![WordTemplate で作成した PDF](Images/Word02.png)

![ExcelTemplate で作成した PDF](Images/Excel02.png)

## 前提条件

- 次のコネクタの接続
    - Microsoft Dataverse
    - OneDrive for Business
    - Word Online (Business)
    - Excel Online (Business)
    - Office 365 Outlook
    - Office 365 ユーザー
- プレミアムコネクタを使用できる Power Automate のライセンス (Microsoft Dataverse と Word Online (Business) で必要)

## 導入

1. [Solutions/OfficeTemplates_1_1_0_0.zip](Solutions/OfficeTemplates_1_1_0_0.zip) を Power Apps の [ソリューション] でインポートし、接続を選択します。
2. アプリ `Office のひな形` を開き、次の 2 つの行を作成します。行を保存してから、`File` 列にファイルをアップロードします。

    | Name | File |
    | :--- | :--- |
    | `WordTemplate` | [Templates/WordTemplate.docx](Templates/WordTemplate.docx) |
    | `ExcelTemplate` | [Templates/ExcelTemplate.xlsx](Templates/ExcelTemplate.xlsx) |

3. フロー `WordTemplate` と `ExcelTemplate` がオンになっていることを確認します。

1.0.0.0 から更新する場合は、Word のひな形を 1.1.0.0 のファイルに置き換えます。以前のひな形には、宛名の項目がありません。

## 使い方

フローを実行し、内容を入力します。

![WordTemplate の入力欄](Images/Run01.png)

`ExcelTemplate` の明細は、1 行に 1 件、`品名,単価,数量` の形で入力します。金額はフローが計算します。

```text
りんご,100,5
みかん,80,3
```

- 品名に、半角のコンマとセミコロン、全角のセミコロンは使えません。
- 単価と数量には、桁区切りのコンマを付けません。
- 正しくない行がある場合は、書類を作成せずに終了します。

## 一時ファイル

フローは、実行した人の OneDrive に、実行ごとに異なる名前で一時ファイルを作成します。一時ファイルは、書類を作成できなかった場合も削除します。

`ExcelTemplate` は、メールを送信した後も数分間は実行中のままです。Excel が使用した直後のファイルは削除できないため、30 秒おきに削除をやり直します。

## 設定

ソリューションの環境変数で変更できます。

| 環境変数 | 既定値 | 内容 |
| :--- | :--- | :--- |
| `ya_officetemplates_folder` | `/OfficeTemplates` | 一時ファイルを作成する OneDrive のフォルダー |
| `ya_officetemplates_word` | `WordTemplate` | Word のひな形の `Name` |
| `ya_officetemplates_excel` | `ExcelTemplate` | Excel のひな形の `Name` |

## ひな形を変更する場合

- Word: 配布しているひな形をコピーして編集します。`Title`、`To`、`Message` のコンテンツコントロールは、削除せずに移動してください。フローは、コントロールの ID で差し込む場所を探します。
- Excel: テーブル `Details` と、その列 `Name`、`UnitPrice`、`Amount`、`Price` を残します。

## ファイル

| パス | 内容 |
| :--- | :--- |
| `Solutions/OfficeTemplates_1_1_0_0.zip` | ソリューション |
| `Solutions/src` | ソリューションを展開したソース |
| `Solutions/OfficeTemplates_1_0_0_0.zip` | 以前のバージョン |
| `Templates` | ひな形 |
| `Images/Flow01.png`、`Images/Flow02.png`、`Images/OWA01.png`、`Images/OWA02.png` | 1.0.0.0 の画面 |

---

Copyright (c) 2022 YA-androidapp(https://github.com/YA-androidapp) All rights reserved.
