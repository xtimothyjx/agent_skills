---
name: notion-todo-dump
description: 把待辦事項寫進使用者 Notion 的 To Do Dump（All Tasks Archive 資料庫），照既有格式填標題、Tag、大綱、關聯與勾選清單。使用時機：使用者說「記到待辦」「放進 tododump／To Do Dump」「幫我註明待辦事項」，或一項工作告一段落、留下明確的下一步要追蹤。
---

# 寫入 Notion 待辦事項（To Do Dump）

使用者的待辦都放在 Notion 的「To Do Dump」頁面。那頁本身不是資料庫，而是幾個內嵌 view；待辦事項實際寫在 **All Tasks Archive(recurring)** 資料庫，勾了 `Inbox (To Do Dump)` 的項目才會出現在 To Do Dump。全程用繁體中文。

- To Do Dump 頁面：`6c0cb9e7-3cf5-4fa5-907b-656dc2bb1181`（頁首寫著「記得要 category 每一項目，幫助做追蹤」）
- 寫入的資料庫：All Tasks Archive(recurring)，data source `collection://45b6510c-adf5-43e8-a737-0eb86ffe11e5`
- 同頁另一個資料庫 Daily Checkout（`collection://7744b35a-…`）是每日習慣與日記，**不要**把待辦寫進去。

## 1. 先查再寫

1. 用 `notion-fetch` 讀 data source 的 schema，確認欄位名稱與 Tag 選項還是下面這些（使用者可能改過）。
2. 用 `notion-query-data-sources`（SQL）查有沒有同一件事、還沒完成的待辦：`Task` 相近且 `Done != 'Done'`。有的話更新那一筆（補大綱、補清單項目），不要重複新增。
3. 這件事和某門課、專案、書、論文有關時，先找到那一頁的網址，準備放進關聯欄。

## 2. 欄位怎麼填

照使用者過去的寫法（例如「Fundamental of semiconductor」「開董事會」「Financial record 20260808」）：

| 欄位 | 填法 |
| --- | --- |
| `Task`（標題） | 短標題：對象＋要做的事，例如 `CCSTF 蘇格拉底問答 CH01–CH12`。課程名稱太長時用縮寫。不要寫成句子。 |
| `Inbox (To Do Dump)` | 一律 `__YES__`，否則不會出現在 To Do Dump。 |
| `Tag` | **每一項至少一個**（頁首規定要分類）。只從現有選項挑：Travel、Work、ALD、Training、Hobby、Fun、Friend & Family、Workout、Health、待辦事項、Typing、Coding、Home、Financial、我們家、Learning。課程、讀書、論文研讀、蘇格拉底問答用 `Learning`；一般雜事用 `待辦事項`；工作相關加 `Work`；寫程式加 `Coding`。沒有合適的選項時，先問使用者要不要新增，不要自己建。 |
| `Done` | 新項目 `Not started`；已經開始做的 `In progress`。 |
| `大綱` | 編號清單 `1. 2. 3.`，每行一個步驟或重點，3–5 行。最後一行可以寫完成條件。 |
| `Date` | 只有使用者給了期限或排程時才填（用 `date:Date:start`，有時刻才設 `is_datetime` = 1）。沒有日期就留空，讓它停在 Dump 裡。不要自己編期限。 |
| `Calendar` | 只有要放進行事曆的時段性事件才勾；其餘 `__NO__`。 |
| 關聯欄 | 有就填：`Classes`（課程）、`Project`（Projects 月誌）、`Books`、`Paper`、`論文`、`文獻`、`研究資料(work)`、`Lcode database`、`Travel Research`。 |
| `URL` | 有外部連結時填 `userDefined:URL`。 |

不要用資料庫的頁面模板（那些是每月照片、運動紀錄等週期任務用的）；`notion-create-pages` 直接建頁，不帶 template。數字類欄位（股、債券、HRV…）不要碰。

## 3. 頁面內文

```markdown
## 背景
一兩句：這件事從哪裡來、目前做到哪裡（附相關頁面的 mention）。

## 待辦清單
- [ ] 子項目一（附對應頁面的 <mention url="..."/>）
- [ ] 子項目二

## 完成條件
- 什麼狀態算做完（例如「12 章都推到已入庫」）。
```

- 一件事有很多個同類子項目（例如 12 章各做一次問答），預設建**一筆待辦＋內文勾選清單**，不要拆成 12 筆塞滿 Inbox。使用者要求分開，或各子項目有不同期限時，才拆成多筆，並用 `Related All Tasks Archive` 互相關聯。
- 引用 Notion 頁面用 `<mention url="..."/>`，不要貼成純文字網址。
- 有尚未查證、要留意的事項，寫進「完成條件」或另起 `## 注意`。

## 4. 完成時更新

使用者回報某個子項目做完時：勾掉清單裡那一項；第一項開始時 `Done` 改 `In progress`；全部完成後改 `Done`。不要刪除待辦，也不要取消勾選 `Inbox`（To Do Dump 的 view 自己會篩選）。

## 5. 回報

一句話說明新增或更新了哪一筆（標題）、用了哪個 Tag、關聯到哪裡，並附頁面連結。若因為沒有合適的 Tag 而用了 `待辦事項`，順帶問一句要不要新增專用的 Tag。
