# 變更紀錄

記錄 AI Model API Pricing Directory 網站嘅建立、功能更新同介面調整。

## 2026-12-19

- 將 `models.json` 入面嘅 OpenAI GPT-6.1 Sol（`openai/gpt-6.1-sol`）升級為 GPT-6.2 Sol（`openai/gpt-6.2-sol`，旗艦級），並更新 Artificial Analysis Intelligence Index 分數為 57.0。
- 從 `models.json`（預設指定模型清單及 `modelIndices`）移除 Google Gemini 4 Hydrogen（`google/gemini-4-hydrogen`），加入 Google Gemini Helium（`google/gemini-helium`，中階，Intelligence Index 55.0），並確認保留 OpenAI GPT-6.3 Astra（`openai/gpt-6.3-astra`，旗艦級，Intelligence Index 64.0）。

## 2026-12-12

- 將 OpenAI GPT-6.3 Astra（`openai/gpt-6.3-astra`）加入 `models.json` 預設指定模型清單（旗艦級），並補入 Artificial Analysis Intelligence Index 分數（64.0）；價格由 OpenRouter API 即時載入。

## 2026-12-11

- 從 `models.json`（預設指定模型清單及 `modelIndices`）移除 Google Gemini 3.8 Flash 同 Gemini 4 Argon，並同步清理 `index.html` 同 `ai_compare.html` 入面嘅 Gemini 4 Argon 舊資料。

## 2026-11-19

- 將 Google Gemini 4 Neon 加入預設指定模型清單，級數列為中階；價格由 OpenRouter API 即時載入。

## 2026-11-14

- 在模型表加入可排序嘅 Intelligence、Coding 同 Agentic Index 欄位；分數由 `models.json` 嘅 `modelIndices` 手動管理，暫無分數會留空顯示。補入 Artificial Analysis 可查到嘅 Intelligence Index；其他指數只保留已有來源嘅分數。
- 預設背景改為白色；使用者切換背景後，會喺同一瀏覽器記住選擇。
- 移除模型說明欄及說明搜尋，`models.json` 不再保存模型說明。
- 將 Google Gemini 4 Hydrogen 同 Anthropic Claude Fable 5.2 加入預設指定模型清單，價格由 OpenRouter API 即時載入。
- 從 OpenRouter 型錄排除 Claude Fable 5.1，改用 5.2。
- 新增 `models.json`，集中管理預設模型、級數、指數及排除型號前綴；修改後推送至 GitHub 即可更新網站。

## 2026-11-09

- 將行高選項更正為可用滑鼠拖曳調整相鄰欄位闊度，並支援鍵盤左右方向鍵調整。
- 新增可排序嘅「模型級數」欄，按模型定位分為旗艦級、高階、中階、輕量級及一般級；未知型號使用名稱提示作粗略分類，並註明非效能測試排名。
- 將「模型級數」欄移至「輸出單價」之後。

## 2026-11-08

- 建立公開 GitHub repository，將 `ai_compare.html` 上傳，並新增 `index.html` 作為網站入口；啟用 GitHub Pages。
- 曾將費用估算器標題由「即時 API 費用估算器」改為「費用估算器」；之後應要求移除整個估算器區塊，並清除相關程式碼。
- 將預設貨幣由 AUD 改為 USD。
- 將模型目錄資料來源改為 OpenRouter 公開 API：載入模型名稱、供應商、價格及說明；價格可切換 USD、AUD、HKD，模型清單支援搜尋及供應商篩選。
- 加入 OpenRouter 模型頁連結、資料載入狀態及來源說明；價格標示為 OpenRouter 報價，唔代表模型供應商直接報價。
- 設定預設顯示以下 8 款模型，並保留切換至完整 OpenRouter 型錄嘅選項：
  - OpenAI GPT-6.1 Sol、GPT-6 Luna、GPT-6.1 Terra
  - Anthropic Claude Opus 5.5、Sonnet 5.5、Haiku 5.5
  - DeepSeek V4.1 Flash
  - MoonshotAI Kimi K3.1 Pro
- 為以上 8 款預設模型加入繁體中文說明；英文介面顯示 OpenRouter 原文。
- 加入 Gemini 4 Argon 至預設指定模型清單，並為模型提供繁體中文說明；價格由 OpenRouter API 即時載入。
- 加入白色／黑色背景切換按鈕，按鈕文字會配合中英文介面更新。
- 從價格表移除「模型 ID」欄，但保留按模型 ID 搜尋。
- 從價格表移除「供應商」欄，保留供應商篩選功能。
- 移除頁面頂部嘅最低輸入／輸出價格、平均價及模型數量統計卡片。
- `index.html` 同 `ai_compare.html` 保持同步。

## 發佈紀錄

- GitHub Pages 網址：[https://tomwong-au1.github.io/ai-compare/](https://tomwong-au1.github.io/ai-compare/)
- 以上網站更新已推送至 `main` 分支。
