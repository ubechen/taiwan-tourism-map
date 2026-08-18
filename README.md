# 台灣旅遊探索地圖｜Taiwan Tourism Odyssey

Taiwan Tourism Odyssey 是一個以互動地圖為核心的台灣旅遊規劃 MVP，整合景點探索、收藏、行程排序、路線估算、分享與 AI 旅遊問答。使用者可以在同一個介面中完成從「找景點」到「排路線」的主要流程，並依個人偏好切換語言、地圖樣式、距離單位與 AI 導遊回答風格。

## 專案特色

### 1. 景點探索與篩選
- 依北部、中部、南部、東部篩選景點
- 依自然美景、歷史文化、夜市美食、城市地標分類
- 支援景點與城市關鍵字搜尋
- 提供列表與網格兩種瀏覽模式
- 點擊景點卡片可將地圖移動至對應位置並開啟資訊 Popup

### 2. 收藏與行程規劃
- 景點可加入／移除收藏
- 景點可加入／移除行程
- 可調整行程停靠點順序
- 地圖 Marker 會顯示行程順序編號
- 即時統計總停靠點、駕車距離與預估時間
- 收藏與行程資料會保存在本機瀏覽器

### 3. 互動式地圖
本專案使用 Leaflet.js 建立地圖互動，並提供多種地圖圖層：

- Standard OpenStreetMap
- CARTO Light Minimalist
- CARTO Dark Mode
- Esri Satellite

使用者可在設定中切換地圖樣式，不需重新整理頁面。

### 4. 路線與距離估算
行程包含兩個以上景點時，系統會透過 OSRM Routing API 計算駕車路線，並在地圖上繪製 Polyline，同時顯示：

- 預估駕車距離
- 預估行車時間
- 總停靠點數量

距離單位可在公里 km 與英哩 mi 之間切換。

若 OSRM Routing API 無法取得結果，程式會退回以景點座標建立直線路徑，避免地圖完全失去行程視覺化。

### 5. Formosa Travel AI 導遊
網站內建 AI 導遊側邊欄，可詢問：

- 台灣景點建議
- 行程安排
- 交通方式
- 夜市與在地美食
- 其他台灣旅遊相關問題

AI 功能直接串接 Google Gemini Generative Language API。使用者可在設定頁輸入自己的 Gemini API Key，並選擇不同回答風格：

- Friendly Guide：友善旅遊導遊
- Concise & Direct：簡潔直接
- Foodie & Culture Enthusiast：偏重美食與文化

程式會依所選 persona 動態調整 System Prompt。

> 注意：目前版本將 API Key 儲存在瀏覽器 LocalStorage，適合作品展示、個人測試與 Prototype。正式產品不建議在前端直接保存或暴露 API Key，應改由 Backend、Serverless Function 或 API Proxy 代為呼叫 Gemini API。

### 6. 個人化設定
新版加入 Settings & Preferences，可設定：

- Gemini API Key
- AI 導遊回答風格
- 地圖 Tile Style
- 距離單位 km／mi
- 清除收藏與行程資料

設定會透過 LocalStorage 保存在使用者本機瀏覽器，重新開啟頁面後仍可保留。

### 7. 中英文介面
網站內建 i18n 字典，可在：

- English
- 繁體中文

之間即時切換。

介面標題、按鈕、搜尋 Placeholder、分類名稱、設定內容與景點資訊會依語言更新。

### 8. 行程分享
系統會將目前行程景點 ID 組合進 URL Query Parameter：

```text
?route=taipei101,jiufen,sunmoonlake
```

其他使用者開啟該網址後，網站會讀取 route 參數並重建行程順序。

### 9. 行程資料匯出
目前支援三種輸出方式：

- JSON：備份完整景點與行程資料
- GeoJSON：輸出景點座標與停靠順序，可供 GIS／地圖工具使用
- Print：產生簡化版旅遊行程摘要，可直接列印或另存 PDF

## UI／UX 設計重點

介面採「側邊控制面板＋大型地圖」的工作區架構，讓景點資訊與空間位置能同時被理解。

主要設計原則：

- 將探索、收藏、行程拆成三個主要工作狀態
- 透過地圖 Marker 與行程編號建立清楚的空間對應
- 使用卡片、Badge、Popup 與 Hover State 提供操作回饋
- 以靛藍與紫色作為主要品牌色，搭配暖色強調重要狀態
- 桌機採左右分欄，較小螢幕改為上下排列
- 使用 Modal 與 Drawer 收納分享、匯出、設定與 AI 功能，避免主介面資訊過載
- 支援即時中英文切換與多種地圖風格

## 技術架構

| 類型 | 技術 |
| --- | --- |
| Frontend | HTML5、Vanilla JavaScript |
| UI Styling | Tailwind CSS |
| Icons | Font Awesome |
| Typography | Google Fonts / Plus Jakarta Sans |
| Interactive Map | Leaflet.js |
| Base Map | OpenStreetMap、CARTO、Esri |
| Routing | OSRM Routing API |
| AI | Google Gemini Generative Language API |
| Local Storage | Web LocalStorage |
| Sharing | URLSearchParams / Query Parameters |
| Data Export | JSON、GeoJSON、Browser Print API |

## 前端狀態管理

此版本沒有使用 React、Vue 或其他前端 Framework，而是透過 Vanilla JavaScript 管理應用程式狀態。

主要狀態包含：

```javascript
currentLang
activeTab
currentViewMode
savedSpotIds
itinerarySpotIds
appSettings
```

其中收藏、行程與設定會分別寫入：

```text
taiwan_saved_spots
taiwan_itinerary_spots
taiwan_app_settings
```

## 專案資料流

```text
景點資料
   ↓
搜尋／區域／分類篩選
   ↓
景點列表與 Leaflet Marker
   ↓
收藏 or 加入行程
   ↓
LocalStorage
   ↓
行程排序
   ↓
OSRM Routing API
   ↓
路線 Polyline＋距離＋時間
   ↓
分享 URL／JSON／GeoJSON／Print
```

AI 導遊流程：

```text
使用者問題
   ↓
讀取 AI Persona 設定
   ↓
建立對應 System Prompt
   ↓
Gemini API
   ↓
顯示旅遊回答
```

## 專案檔案

目前主要程式集中於單一 HTML 檔案：

```text
taiwan_tourism_map.html
README.md
```

若要使用 GitHub Pages，建議將主頁重新命名為：

```text
index.html
```

## 本機執行

本專案使用 CDN 載入 Tailwind CSS、Font Awesome、Leaflet.js 與 Google Fonts，因此不需要 npm install 或 Build Process。

建議使用本機 HTTP Server 執行，而不是直接以 `file://` 開啟。

Python：

```bash
python3 -m http.server 8000
```

開啟：

```text
http://localhost:8000/
```

也可使用 VS Code Live Server 等靜態網站伺服器。

## Gemini API 設定

1. 開啟網站右上角 Settings。
2. 在 Gemini API Key 欄位輸入可使用的 API Key。
3. 選擇 AI Guide Tone。
4. 按下 Save Settings。
5. 開啟 AI Guide 後即可送出旅遊問題。

API Key 會保存在目前瀏覽器的 LocalStorage。

## GitHub Pages 部署

此專案為純前端靜態網站，可直接部署至 GitHub Pages。

基本流程：

1. 將主 HTML 檔重新命名為 `index.html`
2. Push 至 GitHub Repository
3. 進入 Repository Settings
4. 開啟 Pages
5. 選擇要部署的 Branch
6. 儲存後即可由 GitHub Pages 提供靜態網站

由於 OSRM、地圖圖層與 Gemini 都依賴外部服務，部署後仍需要網路連線才能完整使用相關功能。

## 目前限制

這是一個前端 Prototype／MVP，目前仍有以下限制：

- 景點資料目前直接寫在前端 JavaScript 中，並非即時旅遊資料庫
- 景點評分、描述與建議停留時間屬於專案內建資料
- 路線估算依賴公開 OSRM Routing Service
- 外部地圖 Tile Service 必須保持可連線
- Gemini AI 需要有效 API Key 才能正常回答
- API Key 儲存在 LocalStorage，不適合正式 Production 安全需求
- 收藏與行程目前只存在單一瀏覽器，不支援跨裝置同步
- 沒有會員系統、雲端資料庫或後端服務
- 分享連結只保存行程景點 ID 與順序，不包含完整個人偏好設定

## 適合展示的能力

此專案聚焦於：

- UI／UX Information Architecture
- Responsive Web Design
- Interactive Map Experience
- Frontend State Management
- Third-party API Integration
- Route Planning
- Local-first Data Persistence
- Data Export
- Generative AI Integration
- MVP／Prototype Development

它不是單純的旅遊資訊展示頁，而是一個將「景點探索 → 收藏 → 行程規劃 → 路線視覺化 → 分享／匯出 → AI 問答」串成完整操作流程的互動式旅遊工具。
