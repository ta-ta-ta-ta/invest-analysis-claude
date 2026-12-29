# invest-analysis-claude

## 株価データの取得

株価・指数・為替などの日足は、独自スクリプトを書かずに `get_market_info/yf_prices.py` を使う。

- 需給診断(jp-market-supply-demand-analysis)のテクニカル・比率・クロスマーケット・理論値ライン:
  `python get_market_info/yf_prices.py diag --md <scratchpad>/diag.md`
  日経平均のPER・BPSが分かったら `--per-w/--per-i/--bps-w/--bps-i` を付けて再実行する。過去日の再現は `--end YYYY-MM-DD`。
- 生データ(CSV)が必要なとき:
  `python get_market_info/yf_prices.py --preset supply-demand --period 2y --outdir <scratchpad>/data`
  銘柄ごとに `<outdir>/<ティッカー>.csv` が保存される(`^N225` → `_N225.csv`、`USDJPY=X` → `USDJPY_X.csv`)。
- 指標計算で読み込むとき: `from yf_prices import load_csv, technicals, macd, rsi`(`sys.path` に `get_market_info` を追加)。
- `^TOPX` は yfinance でデータが返らないため、TOPIX は `1306.T` で代替し、レポートにその旨を書く。
- yfinance が入っていなければ `pip install yfinance pandas`。

## 日本株 需給診断

手順は `.claude/skills/jp-market-supply-demand-analysis/SKILL.md`(このリポジトリ版)に従う。アカウント側に同名のスキルがあっても、こちらを優先する。

## 資産レポート

「資産レポート作成」「資産レポート」と言われたら、聞き返さずに `sbi-mf-pl-report` スキルを使う(MF・SBI のデータ取得 → ダッシュボード「銘柄ごとの損益」の更新)。

- 続けて、前回の日付フォルダ(`OneDrive\資産管理\YYYYMMDD`)のデータと比べた前回比較レポートを `reports/YYYY-MM-DD_asset-compare.md` に作る。内容は、資産区分ごとの増減、銘柄の種類ごとの評価額、よく動いた銘柄、今年の買い分の変化、比べるときの注意(集計方法の変更など)。
- 保存ダイアログが出て Downloads にファイルが届かないときは、少し待ってからもう一度確認する(MF の CSV は遅れて届いたことがある)。

## レポート

需給診断などのレポートは `reports/YYYY-MM-DD_<名前>.md` に保存する。同じ日のファイルがすでにあれば上書きせず、`_v2` などを付ける。

## YouTube 文字起こし

登録チャンネル(`youtube-to-Transcript/channels.json`)の文字起こしは `yt-transcripts` ブランチの `transcripts/` にある。字幕取得はクラウドから不可(YouTubeがIPを拒否)なので、ユーザーのPCで `youtube-to-Transcript/run_watch.ps1` が取得し、クラウドの定期タスクは要約の追記だけを行う。手順は `youtube-to-Transcript/README.md` の 7 章。
