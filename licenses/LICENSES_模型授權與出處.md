# 模型授權與出處

## 兩個人體模型（男、女；選項 B）

- 來源：MakeHuman 基礎人體網格（hm08）與形變目標，經 MPFB 2.0.18 在 Blender 4.2 匯出。
- 授權：**CC0 1.0 公眾領域貢獻宣告**（可自由使用、修改、商用）。
  - 官方授權聲明：<https://github.com/makehumancommunity/makehuman/blob/master/LICENSE.md>
    - 第 C 節：基礎網格、形變目標（含生殖器相關目標）、貼圖、眼球等資產為 CC0 1.0。
    - 第 D 節：MakeHuman／MPFB 的輸出（匯出檔、渲染、截圖）視為使用者資料，專案不主張權利。
  - `base.obj` 與皮膚 `.mhmat` 檔頭亦寫明「explicitly released as CC0 in september 2020」。
  - 著作權人（釋出 CC0 當時）：Data Collection AB（https://www.datacollection.se）、Joel Palmius、Jonas Hauquier。
- 系統資產包（皮膚、眼球等高多邊形眼睛）：<https://files.makehumancommunity.org/asset_packs/makehuman_system_assets/>（CC0）。
- 產生工具 MPFB 2.0.18：<https://extensions.blender.org/add-ons/mpfb/>。附加元件本身是 GPL，但官方明言其輸出不受此限。
- **外生殖器**：使用 MakeHuman 基礎網格內建的幾何（男：陰莖、陰囊；女：外陰），屬醫學教學模型等級的簡化解剖，不是掃描級。授權同為 CC0。精細度在本包中已細分（高精細級約 43 萬三角形）。
- 沒有使用 Mixamo、來源不明的 Sketchfab 模型、非商用限定模型或 SMPL 系列授權的模型。

## 本包對模型做過的處理（處理後的檔案仍可視為 CC0 衍生品）

1. 以 MPFB 套用「自然均衡」臉部形變（略放大眼睛、略豐唇、略窄鼻、橢圓頭型，不過度），並依性別設定宏觀比例。
2. 身體細分：高精細為 Subdivision Surface 第 2 級（428,096 個三角形）；輕量版為較低細分（64,214 個三角形）。
3. 套用 MakeHuman CC0 年輕皮膚貼圖，連同環境光遮蔽烘焙成頂點顏色（COLOR_0，線性 RGB）；另塗淡淡眉毛。頭皮原先帶有貼圖髮區的橘紅色，已改為接近前額的中性膚色並保留明暗。
4. 兩顆眼球以頂點顏色畫出瞳孔、虹膜、眼白。
5. 位置統一：公尺、Y 向上、人物面向 +Z、人物的左手在 +X、腳底在 y = 0、身體左右置中。
6. 沒有使用 Draco 或 meshopt 壓縮（純 glTF 二進位 .glb）。高精細檔的索引為 uint32。

## 其他

- three.js r160（已內建於現有電子書）：MIT License。
- 穴位定位：WHO《WHO Standard Acupuncture Point Locations in the Western Pacific Region》(2008)，沿用現有電子書 README 的出處寫法。
- 轉檔工具：Blender 4.2 LTS（GPL，只當工具用，檔案內不含其程式碼）。

## 本書（交接包 B 之後）再做的修改

以下修改後的模型（`models/male_hi.glb`、`models/female_hi.glb`）仍以 CC0 1.0 釋出：

1. 外生殖器重建（男：陰莖、龜頭、陰囊；女：大陰唇、陰唇間裂、陰蒂包皮、小陰唇邊緣），以符號距離場建模後，在約 0.8–0.9 mm 的格點上重新生成網格，再與身體縫合成同一網格。
2. 臉部柔化（眼瞼、鼻翼、下顎、嘴寬），膚色與頭皮色調整理，肛門部位上色。
3. 新的眼球網格（程序產生的虹膜與角膜）。
4. 眉毛不在模型檔內，由檢視器以程序繪製的貼圖投影上去。

## 第二階段（2026-12-07）再做的修改

以下仍以 CC0 1.0 釋出，沒有加入任何外部素材：

1. 臉部依參考圖 A 款微調：只移動原網格頂點（閉唇、臉型、杏眼與外眼角、男性下顎線、女性鵝蛋臉），沒有換模型、沒有改網格拓樸。
2. 頭髮：`models/*_hi.glb` 內新增獨立的 `hair` 網格（男短平頭外殼、女長髮），由本書程式依頭皮形狀產生；髮絲紋理在著色器中程序產生。
3. 拉近才載入的胸部細節補片：`models/*_detail.glb`，由原網格細分一次產生。
4. 剖面圖（女乳房、男胸部、女骨盆、男骨盆）為本書自行繪製的示意圖，內容依 Gray's Anatomy 第 42 版與 Clinically Oriented Anatomy 第 9 版，未複製任何書中圖片。

## 第四輪（2026-12-07 下午）：MakeHuman CC0 素材

- 臉部 v2：小蘭以 MakeHuman／MPFB 2.0.18 的 CC0 臉部 targets 產生的位移（`臉部調整_給Claude.zip`），本書另做局部調整（女嘴唇加厚保留 35%、下巴 75%；男眉弓 55%；閉唇、鼻頭、微笑）。
- 皮膚：MakeHuman 系統資產 young_asian_female／young_asian_male 的顏色貼圖（CC0），依 hm08 預設 UV 烘成高模頂點色後調亮、調暖。
- 頭髮：女 ponytail01（高馬尾，小蘭拉長到肩下約 20 cm）、男 short01；睫毛：女 eyelashes02、男 eyelashes01；眉毛：男 eyebrow009；眼球：HighPolyEyes＋brown。皆為 MakeHuman 系統資產 CC0（逐項清單見 `MakeHuman素材授權_小蘭整理.md`）。
- 女眉毛：系統的 eyebrow006 太細（只是一條線），改用本書自繪的柳葉眉（程式產生，CC0）。
