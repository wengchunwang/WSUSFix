# WSUS 全功能修復工具操作指南  
## WSUS Smart Fix – Full Integrated Edition

本工具是一套針對企業 AD 環境設計的 Windows Update 自動化維運方案，旨在解決 WSUS 連線失敗、頻寬擠爆、以及更新資料庫損毀等常見問題。

## 檔案清單與路徑

| 檔案名稱 | 建議存放路徑 | 說明 |
| --- | --- | --- |
| `WSUS_Full_Integrate.ps1` | `\\AD\Scripts\` | 核心 PowerShell 腳本，包含診斷與修復邏輯。 |
| `DeployWSUS.cmd` | `\\AD\Scripts\` | GPO 呼叫用的 Batch 檔，負責跳過權限限制。 |
| **報表目錄** | `\\NAS\LogFiles\WSUS\` | 集中存放全公司電腦回傳的 HTML 與 TXT 報告。 |

---

## 執行模式說明

本腳本支援三種執行等級，可根據現場狀況彈性切換：

### 1. 診斷模式 (Default)

* **指令**：直接執行腳本（不帶參數）。
* **用途**：檢查單機狀態，不更動任何系統設定。
* **產出**：僅生成健康報告。

### 2. 標準修復模式 (-Apply)

* **指令**：`.\WSUS_Full_Integrate.ps1 -Apply`
* **用途**：**GPO 大規模派送建議使用**。
* **內容**：強制設定 Registry、優化 BITS 限速、啟動 P2P 模式、重啟服務並掃描。

### 3. 核彈級修復模式 (-Apply -Force)

* **指令**：`.\WSUS_Full_Integrate.ps1 -Apply -Force`
* **用途**：針對「死活修不好」或「顯示 0x8024 錯誤」的頑固電腦。
* **內容**：**刪除 `SoftwareDistribution` 目錄**、重建 BITS 隊列、清空更新快取。
  （可能會重新下載更新，請避免在上班尖峰時段執行）

---

## GPO 部署指引

若要針對全公司電腦進行自動化優化，請在 AD GPO 中進行以下設定：

1. **路徑**：`電腦設定` -> `原則` -> `Windows 設定` -> `指令碼` -> `啟動`。
2. **指令名稱**：`powershell.exe`
3. **參數設定**：
```text
-ExecutionPolicy Bypass -File "\\AD\Scripts\WSUS_Full_Integrate.ps1" -Apply -GPOName "WSUS_Fix_2026"

```



---

## IT 巡檢與驗收指引

腳本執行後會自動將報告寫入 NAS。管理員僅需檢查 HTML 報表：

### 關鍵健康指標

* **標題顏色**：
* <span style="color:green">**綠色 (OK)**</span>：Registry 網址正確且受原則控管。
* <span style="color:red">**紅色 (WARN)**</span>：設定被竄改或服務異常。


* **三大指標檢查**：
1. **Registry WSUS URL**：確認指向 `http://10.162.1.129:8530`。
2. **DownloadMode**：應為 `1` (LAN P2P)，代表辦公室電腦已啟動互傳，節省外部頻寬。
3. **BITS 任務數**：確認是否有檔案正在下載或待命。



---

## 注意事項

1. **NAS 權限**：確保 `Domain Computers` 群組對 NAS Log 資料夾具備「寫入/修改」權限。
2. **頻寬管控**：腳本預設限制 BITS 速度為 **1 Mbps**，避免辦公室網路被更新擠爆。
3. **日誌維護**：腳本具備自動清理功能，預設保留 **30 天** 內的 Log 檔案。
4. **安全設計說明**：
   本工具不會嘗試刪除 SYSTEM / TrustedInstaller 擁有的 BITS 任務，
   僅在 -Force 模式下重建 BITS Datastore，以避免誤刪系統更新或 Office 任務。

---

**版本資訊**：v1.0 (2026-01-07)

**適用環境**：Windows 10 / Windows 11 / AD Domain Join

**維護者**：IT 管理小組
