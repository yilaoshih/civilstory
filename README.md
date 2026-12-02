# 島嶼尋光｜公民課對話闖關

國中公民課的對話式闖關遊戲。這個儲存庫就是正式網站，由 GitHub Pages 直接發布（https://yilaoshih.github.io/civilstory/）。

| 檔案 | 用途 |
|---|---|
| `index.html` | 遊戲頁面，含學生的遊戲畫面和「老師後台」（改網站就改這個檔） |
| `config.js` | 後台網址（Google Apps Script 網頁應用程式，結尾是 `/exec`） |
| `config.example.js` | `config.js` 的範本，不會被網站讀取 |
| `img/` | 遊戲用的圖片 |

劇情、題目、答案、學生帳號與成績都不在這裡，存放在老師的 Google 試算表；後台程式是 Apps Script「島嶼尋光後台」，不在這個儲存庫。

## 維護規則（2026-12-03 起，以這個儲存庫為準）
1. **這裡的 `index.html` 是網站唯一的正式版本。** 改網站前先 pull 最新版，直接改 `index.html`，不要用別處建置出來的檔案整份覆蓋。
2. **不要用空白的 `config.js` 覆蓋。** 更新網站只需要上傳 `index.html`。
3. **不要放進含題目、答案、通關金鑰或學生資料的檔案。** 含答案的示範檔（原本的 `demo.html`）已在 2026-12-03 移走，備份在私人儲存庫。
4. 每次改 `index.html`，都要確認它呼叫的後台操作在線上的 Apps Script 都存在；改後台程式要由老師貼到 Apps Script 並重新部署。

這個網站由 Claude 維護。要修改畫面或功能，請在 Claude 專案「課程遊戲化網站」裡提出。
