# anime-recommender-bot
 
## 動漫聚集地 アニメが集まる場所

> 整合 ACG（動畫、漫畫、遊戲）資訊的 LINE 聊天機器人，提供一站式動漫服務。

![Python](https://img.shields.io/badge/Python-3.8+-blue?logo=python)
![LINE Bot SDK](https://img.shields.io/badge/LINE%20Bot%20SDK-3.x-green?logo=line)
![Flask](https://img.shields.io/badge/Flask-2.x-lightgrey?logo=flask)

---

## 🎬 Demo 影片

<div align="center">
   
[![動漫聚集地 Demo](https://img.youtube.com/vi/r_N9pAczRrw/0.jpg)](https://youtu.be/r_N9pAczRrw?si=1DT1U0rqTjOeu4_e)
 
> 點擊上方圖片觀看實際操作影片：[YouTube 連結](https://youtu.be/r_N9pAczRrw?si=1DT1U0rqTjOeu4_e)
 
</div>

---

## 📎 附件

- [📊 動漫聚集地 期末企劃簡報](https://drive.google.com/file/d/1CuUDSE1lLXe2Jf86Ntz8nKAVqQ8oA3Q1/view?usp=sharing)

---

## 📖 專案簡介

**動漫聚集地** 是一個以 LINE Bot 為介面的動漫推薦與資訊整合平台。整合多個 ACG 相關網站的功能與資訊，並開發圖片辨識角色的特色功能，讓使用者無需在多個網站間切換，即可獲得完整的動漫體驗。

---

## ✨ 功能介紹

### 1. 愛看啥類別
依照使用者喜好，從六大類別中推薦動漫：
- **王道 / 校園 / 戀愛 / 運動 / 喜劇 / 異世界**
- 每次隨機推薦 5 部，並以輪播卡片呈現封面、人氣、上架時間與觀看連結
- 可選擇「繼續推薦」持續接收新推薦

### 2. 今天來看啥
給選擇困難的使用者！隨機從所有類別中挑選一部動漫推薦，附上觀看連結。

### 3. 照片搜一下
上傳動漫人物圖片，機器人會透過 **Google Cloud Vision API** 進行影像辨識，比對內建角色資料庫，回傳角色名稱、出自動漫及觀看連結。

目前支援角色：
| 角色 | 動漫 |
|------|------|
| 五條悟 | 咒術迴戰 |
| 多啦A夢 | 多啦A夢 |
| 桐谷和人 | 刀劍神域 |
| 工藤新一 | 名偵探柯南 |
| 魯夫 | 航海王 |
| 鳴人 | 火影忍者 |

### 4. 本季度新番
選擇年份（2023 / 2024）與季度（冬 / 春 / 夏 / 秋），從 MyAnimeList 爬取當季新番，以輪播卡片呈現。

### 5. 播放排行榜
顯示今日播放次數前 5 名的動畫排行，包含動漫名稱、觀看人數、集數與連結。

### 6. ACG 展覽資訊
查詢近期 ACG 相關展覽，分為三大類：
- **A：動漫展**（爬取 e-muse 動漫展覽資訊）
- **C：漫畫展**（爬取 CCPA 台灣漫畫展資訊）
- **G：電玩展**（爬取 TGS 台灣遊戲展資訊）

---

## 🛠️ 技術架構

### 系統模組

```
動漫聚集地 LINE Bot
├── 訊息處理（Flask + LINE Bot SDK）
├── 動漫推薦（CSV 資料 + 隨機抽取）
├── 季度新番（MyAnimeList 爬蟲）
├── 播放排行榜（CSV 資料 + 排序）
├── 影像辨識（Google Cloud Vision API + SQLite）
└── ACG 展覽（BeautifulSoup 多站爬蟲）
```

### 使用技術

| 類別 | 技術 |
|------|------|
| Web 框架 | Flask |
| LINE 整合 | line-bot-sdk |
| 爬蟲 | requests, BeautifulSoup4 |
| 影像辨識 | Google Cloud Vision API |
| 資料庫 | SQLite3 |
| 資料處理 | csv, random |

---

## 🚀 安裝與執行

### 環境需求

- Python 3.8+
- LINE Messaging API 帳號
- Google Cloud Vision API 服務帳號金鑰

### 部署至 Render

本專案部署於 [Render](https://render.com/)。

1. 將專案 push 至 GitHub
2. 在 Render 建立新的 **Web Service**，連結此 repo
3. 設定以下環境變數（Environment Variables）：
   - `CHANNEL_ACCESS_TOKEN`
   - `CHANNEL_SECRET`
4. 部署完成後，將 Render 提供的網址設為 LINE Bot Webhook URL：
   ```
   https://<your-render-app>.onrender.com/callback
   ```

---

## 📁 專案結構

```
anime-recommender-bot/
├── app.py                          # 主程式
├── requirements.txt                # 套件需求清單
├── .gitignore
├── LICENSE
├── anime_characters.db             # 角色資料庫（自動建立）
├── 2024-05-28_anime_rankings.csv   # 播放排行榜資料
├── 王道.csv                        # 動漫推薦資料（各類別）
├── 校園.csv
├── 戀愛.csv
├── 運動.csv
├── 喜劇.csv
├── 異世界.csv
├── 五條悟.jpg                      # 角色辨識測試圖片
├── 多啦A夢.jpg
├── 工藤新一.png
├── 桐谷和人.jpg
└── 鳴人.jpg
```

---

## 👥 開發團隊

| 姓名 | 系級 | 負責功能 |
|------|------|---------|
| 鄭凱峻 | 資科一B | 本季度新番 |
| 鄭齊 | 資科一B | 愛看啥類別、今天來看啥 |
| 楊珽皓 | 政三A | 播放排行榜、成果影片製作、創作理念報告 |
| 余昭萱 | 中三B | 照片搜一下、系統模組圖、簡報製作 |
| 陳祥瑋 | 資科一B | ACG 展覽資訊、甘特圖、系統流程圖、LINE Bot 串接/功能整合 |

---

## 🔮 未來優化方向

- 豐富動漫角色資料庫，納入更多角色與影像辨識關鍵字
- 自行研發動漫影像辨識模型，取代 Google Vision 通用模型
- 將各類別動漫資料移至資料庫統一管理，取代 CSV 檔
- 優化爬蟲流程，降低機器人回應時間
- 新增更多資訊，如動漫主題曲、原作漫畫等

---

## 📄 授權

本專案為東吳大學程式設計期末專題，僅供學習交流使用。
