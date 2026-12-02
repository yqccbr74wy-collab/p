# <!DOCTYPE html>
<html lang="zh-Hant">
<head>
  <meta charset="UTF-8" />
  <meta name="viewport" content="width=device-width, initial-scale=1.0" />
  <title>香調匹配庫 · SCENT ARCHIVE｜系統功能專題刊物</title>

  <!-- Tailwind CSS -->
  <script src="https://cdn.tailwindcss.com"></script>

  <!-- Google Fonts: Cormorant Garamond, Playfair Display, Noto Serif TC, Noto Sans TC -->
  <link rel="preconnect" href="https://fonts.googleapis.com" />
  <link rel="preconnect" href="https://fonts.gstatic.com" crossorigin />
  <link href="https://fonts.googleapis.com/css2?family=Cormorant+Garamond:ital,wght@0,500;0,600;0,700;1,500;1,600&family=Noto+Sans+TC:wght@300;400;500;700&family=Noto+Serif+TC:wght@400;600;700;900&family=Playfair+Display:ital,wght@0,500;0,700;1,500&display=swap" rel="stylesheet" />

  <script>
    tailwind.config = {
      theme: {
        extend: {
          colors: {
            archivalPaper: '#F5F1EA',
            creamLinen: '#EFE9DF',
            espressoInk: '#1A1816',
            sepiaTaupe: '#6E655B',
            antiqueBrass: '#967846',
            terracotta: '#8C3B2B',
            hairline: '#D4CBC0',
          },
          fontFamily: {
            editorial: ['"Cormorant Garamond"', '"Playfair Display"', '"Noto Serif TC"', 'serif'],
            serif: ['"Noto Serif TC"', '"Cormorant Garamond"', 'serif'],
            sans: ['"Noto Sans TC"', 'sans-serif'],
          },
        },
      },
    };
  </script>

  <style>
    html, body {
      background-color: #F5F1EA;
      color: #1A1816;
      font-family: 'Noto Sans TC', sans-serif;
      overflow: hidden;
      user-select: none;
      -webkit-font-smoothing: antialiased;
    }

    /* Fine Vintage Archival Paper Grain */
    .archival-texture {
      background-image:
        radial-gradient(rgba(26, 24, 22, 0.04) 1px, transparent 0),
        linear-gradient(to bottom, rgba(255, 255, 255, 0.25), rgba(239, 233, 223, 0.35));
      background-size: 22px 22px, 100% 100%;
    }

    /* Double-Ruled Vintage Editorial Frame */
    .vintage-double-frame {
      border: 1px solid #1A1816;
      box-shadow: inset 0 0 0 4px #F5F1EA, inset 0 0 0 5px #967846;
    }

    /* Slide Transition */
    .slide {
      position: absolute;
      inset: 0;
      opacity: 0;
      visibility: hidden;
      transform: translateY(14px);
      transition: opacity 0.55s cubic-bezier(0.22, 1, 0.36, 1),
                  transform 0.55s cubic-bezier(0.22, 1, 0.36, 1),
                  visibility 0.55s;
      overflow-y: auto;
      padding-bottom: 5.25rem;
    }

    .slide.active {
      opacity: 1;
      visibility: visible;
      transform: translateY(0);
      z-index: 10;
    }

    /* Minimal Scrollbar */
    .slide::-webkit-scrollbar {
      width: 4px;
    }
    .slide::-webkit-scrollbar-track {
      background: transparent;
    }
    .slide::-webkit-scrollbar-thumb {
      background: #967846;
    }

    /* Vintage Drop Cap */
    .retro-dropcap::first-letter {
      float: left;
      font-family: 'Cormorant Garamond', 'Noto Serif TC', serif;
      font-size: 2.9rem;
      line-height: 0.85;
      padding-top: 3px;
      padding-right: 9px;
      font-weight: 700;
      color: #8C3B2B;
    }

    /* Grid Overview Mode */
    body.overview-mode .slide {
      position: relative;
      opacity: 1 !important;
      visibility: visible !important;
      transform: none !important;
      height: auto;
      min-height: 290px;
      border: 1px solid #1A1816;
      background-color: #EFE9DF;
      padding: 1.5rem;
      cursor: pointer;
      transition: transform 0.25s ease, box-shadow 0.25s ease;
      overflow: hidden;
    }
    body.overview-mode .slide:hover {
      transform: translateY(-4px) !important;
      box-shadow: 0 10px 24px rgba(26, 24, 22, 0.12);
    }
    body.overview-mode .slide.active-thumb {
      border: 1.5px solid #8C3B2B;
      box-shadow: inset 0 0 0 3px #F5F1EA, inset 0 0 0 4px #8C3B2B;
    }
    body.overview-mode #slides-container {
      display: grid;
      grid-template-columns: repeat(auto-fill, minmax(330px, 1fr));
      gap: 1.75rem;
      padding: 5.25rem 2rem 6.25rem 2rem;
      overflow-y: auto;
      height: 100vh;
    }
  </style>
</head>
<body class="archival-texture h-screen w-screen relative">

  <!-- Minimalist Running Editorial Header -->
  <header id="running-header" class="fixed top-0 left-0 right-0 z-30 px-6 md:px-12 py-3 bg-archivalPaper/95 backdrop-blur-sm border-b border-espressoInk/25 flex items-center justify-between">
    <div class="flex items-center gap-3">
      <span class="font-editorial font-bold text-sm sm:text-base tracking-[0.26em] uppercase text-espressoInk">
        SCENT ARCHIVE
      </span>
      <span class="text-antiqueBrass">·</span>
      <span class="font-serif text-xs sm:text-sm font-semibold tracking-widest text-sepiaTaupe">
        香調匹配庫功能報告
      </span>
    </div>
    <div class="flex items-center gap-4">
      <span id="header-folio" class="hidden md:inline-block font-editorial italic text-xs tracking-[0.2em] text-sepiaTaupe">
        EDITION NO. 01 · P. 01
      </span>
      <a href="https://npust-class.cpho.workers.dev/scent/" target="_blank" rel="noopener noreferrer"
         class="inline-flex items-center gap-1.5 text-xs font-medium tracking-[0.15em] px-3.5 py-1.5 border border-espressoInk text-espressoInk hover:bg-espressoInk hover:text-archivalPaper transition-colors">
        <span>前往原型</span>
        <span>↗</span>
      </a>
    </div>
  </header>

  <!-- Main Slides Container -->
  <main id="slides-container" class="relative w-full h-full">

    <!-- =========================================================
         SLIDE 1: VINTAGE LUXURY EDITORIAL COVER (封面專題)
    ========================================================== -->
    <section class="slide active flex flex-col justify-center px-5 sm:px-10 md:px-14 pt-16" data-title="封面 · 香調匹配庫">
      <div class="max-w-5xl mx-auto w-full my-auto vintage-double-frame bg-archivalPaper/90 px-6 sm:px-10 md:px-14 py-6 sm:py-8">

        <!-- Top Issue Metadata Bar -->
        <div class="flex flex-wrap items-center justify-between gap-2 text-[10px] sm:text-xs font-editorial tracking-[0.24em] uppercase text-sepiaTaupe border-b border-espressoInk/30 pb-3">
          <span>ISSUE NO. 01 · DECEMBER 2026</span>
          <span class="text-antiqueBrass font-semibold">OLFACTORY JOURNAL · PINGTUNG EDITION</span>
          <span class="hidden sm:inline">PROTOTYPE SYSTEM REPORT</span>
        </div>

        <!-- Editorial Masthead -->
        <div class="text-center pt-5 pb-4 sm:pt-6 sm:pb-5 border-b border-espressoInk/20">
          <p class="font-editorial italic text-xs sm:text-sm tracking-[0.35em] uppercase text-antiqueBrass mb-2">
            SCENT ARCHIVE · OLFACTORY JOURNAL
          </p>
          <h1 class="font-serif text-4xl sm:text-6xl md:text-7xl font-black tracking-[0.14em] text-espressoInk leading-tight">
            香調匹配庫
          </h1>
          <p class="font-serif text-sm sm:text-base md:text-lg text-sepiaTaupe tracking-[0.12em] mt-2.5">
            依天氣、穿搭與場合挑今天那一瓶 — 示範原型系統功能報告
          </p>
        </div>

        <!-- Center Archival Cover Spread: Left Callouts + Engraved Flacon + Right Callouts -->
        <div class="grid grid-cols-1 lg:grid-cols-12 gap-6 items-center py-5 sm:py-6">

          <!-- Left Cover Story Callouts -->
          <div class="lg:col-span-4 space-y-5 order-2 lg:order-1">
            <div class="border-t border-espressoInk/25 pt-3">
              <span class="font-editorial italic text-xs tracking-[0.22em] text-terracotta font-semibold block mb-1">
                01 / CLIMATE & STYLE ENGINE
              </span>
              <h2 class="font-serif text-base sm:text-lg font-bold text-espressoInk">
                氣象與穿搭演算法
              </h2>
              <p class="text-xs text-sepiaTaupe leading-relaxed mt-1">
                串接屏東內埔 Open-Meteo 即時溫濕度，結合穿搭風格與場合禮儀精準評分。
              </p>
            </div>

            <div class="border-t border-espressoInk/25 pt-3">
              <span class="font-editorial italic text-xs tracking-[0.22em] text-antiqueBrass font-semibold block mb-1">
                02 / CURATED REPOSITORY
              </span>
              <h2 class="font-serif text-base sm:text-lg font-bold text-espressoInk">
                27 款香調資料庫
              </h2>
              <p class="text-xs text-sepiaTaupe leading-relaxed mt-1">
                內建經典香調金字塔與 8 瓶示範香水，本機儲存兼顧隱私與流暢體驗。
              </p>
            </div>
          </div>

          <!-- Center: Minimalist Apothecary Flacon Line-Engraving Illustration -->
          <div class="lg:col-span-4 flex flex-col items-center justify-center order-1 lg:order-2">
            <div class="w-48 h-56 sm:w-52 sm:h-60 border border-espressoInk/40 bg-creamLinen/70 p-3 flex flex-col items-center justify-center relative">
              <div class="absolute inset-1.5 border border-antiqueBrass/50 pointer-events-none"></div>
              <span class="font-editorial text-[9px] tracking-[0.28em] uppercase text-sepiaTaupe mb-1">
                FIG. I · ARCHIVAL FLACON
              </span>

              <!-- Copperplate Line-Engraving Perfume Bottle & Botanical Sprig SVG -->
              <svg class="w-36 h-44 text-espressoInk" viewBox="0 0 180 220" fill="none" stroke="currentColor">
                <!-- Minimalist Botanical Stem Behind -->
                <path d="M124 182 C132 145, 138 112, 130 72" stroke="#967846" stroke-width="1" stroke-dasharray="2 2" />
                <ellipse cx="137" cy="115" rx="8" ry="3.5" transform="rotate(-28 137 115)" stroke="#967846" stroke-width="1" />
                <ellipse cx="125" cy="95" rx="7" ry="3" transform="rotate(25 125 95)" stroke="#967846" stroke-width="1" />

                <!-- Apothecary Ground-Glass Stopper -->
                <path d="M74 22 H106 L102 36 H78 Z" stroke-width="1.2" fill="#EFE9DF" />
                <rect x="81" y="36" width="18" height="14" stroke-width="1.2" />
                <!-- Ribbed Collar -->
                <rect x="75" y="50" width="30" height="7" stroke-width="1.2" fill="#967846" fill-opacity="0.2" />
                <line x1="80" y1="50" x2="80" y2="57" stroke-width="0.8" />
                <line x1="85" y1="50" x2="85" y2="57" stroke-width="0.8" />
                <line x1="90" y1="50" x2="90" y2="57" stroke-width="0.8" />
                <line x1="95" y1="50" x2="95" y2="57" stroke-width="0.8" />
                <line x1="100" y1="50" x2="100" y2="57" stroke-width="0.8" />

                <!-- Flacon Shoulders & Body -->
                <path d="M75 57 L48 76 V188 H132 V76 L105 57 Z" stroke-width="1.3" fill="#F5F1EA" />
                <!-- Inner Liquid Level Line -->
                <line x1="52" y1="102" x2="128" y2="102" stroke="#967846" stroke-width="0.9" stroke-dasharray="3 2" />
                <rect x="52" y="102" width="76" height="82" fill="#967846" fill-opacity="0.08" stroke="none" />

                <!-- Apothecary Paper Label -->
                <rect x="61" y="92" width="58" height="76" fill="#F5F1EA" stroke="#1A1816" stroke-width="1" />
                <rect x="64" y="95" width="52" height="70" fill="none" stroke="#967846" stroke-width="0.6" />
                <text x="90" y="113" text-anchor="middle" fill="#1A1816" stroke="none" font-family="Cormorant Garamond, serif" font-size="8.5" font-weight="700" letter-spacing="1.5">N° 01</text>
                <line x1="72" y1="119" x2="108" y2="119" stroke="#8C3B2B" stroke-width="0.8" />
                <text x="90" y="135" text-anchor="middle" fill="#1A1816" stroke="none" font-family="Noto Serif TC, serif" font-size="9.5" font-weight="700" letter-spacing="1">香調匹配</text>
                <text x="90" y="152" text-anchor="middle" fill="#6E655B" stroke="none" font-family="Cormorant Garamond, serif" font-size="6.5" letter-spacing="1.2">WINTER 2026</text>
              </svg>
            </div>
          </div>

          <!-- Right Cover Story Callouts -->
          <div class="lg:col-span-4 space-y-5 order-3 lg:text-right">
            <div class="border-t border-espressoInk/25 pt-3">
              <span class="font-editorial italic text-xs tracking-[0.22em] text-terracotta font-semibold block mb-1">
                03 / RITUAL & LAYERING
              </span>
              <h2 class="font-serif text-base sm:text-lg font-bold text-espressoInk">
                部位與疊香美學
              </h2>
              <p class="text-xs text-sepiaTaupe leading-relaxed mt-1">
                依溫濕度動態調整脈搏點或衣擺噴灑，並提供雙瓶互補疊香層次處方。
              </p>
            </div>

            <div class="border-t border-espressoInk/25 pt-3">
              <span class="font-editorial italic text-xs tracking-[0.22em] text-antiqueBrass font-semibold block mb-1">
                04 / RELATIONAL ARCHITECTURE
              </span>
              <h2 class="font-serif text-base sm:text-lg font-bold text-espressoInk">
                四表資料庫架構
              </h2>
              <p class="text-xs text-sepiaTaupe leading-relaxed mt-1">
                完全公開 0–100 分加減分矩陣、4 大關聯式資料表與安全用香禮儀規範。
              </p>
            </div>
          </div>
        </div>

        <!-- Bottom Cover Action Strip -->
        <div class="pt-4 border-t border-espressoInk/30 flex flex-col sm:flex-row items-center justify-between gap-4">
          <div class="text-[11px] font-editorial tracking-[0.18em] uppercase text-sepiaTaupe text-center sm:text-left">
            CURATED BY NPUST SCENT ARCHIVE · 0–100 EXPLAINABLE SCORING
          </div>
          <div class="flex flex-wrap items-center justify-center gap-3">
            <button id="enter-issue-btn"
                    class="px-6 py-2.5 bg-espressoInk text-archivalPaper hover:bg-terracotta transition-colors text-xs sm:text-sm font-serif tracking-[0.18em] font-semibold">
              翻閱專刊 / ENTER ISSUE →
            </button>
            <a href="https://npust-class.cpho.workers.dev/scent/" target="_blank" rel="noopener noreferrer"
               class="px-4 py-2.5 border border-antiqueBrass text-espressoInk hover:bg-creamLinen transition-colors text-xs sm:text-sm font-serif tracking-[0.12em]">
              開啟線上原型 ↗
            </a>
          </div>
        </div>

      </div>
    </section>

    <!-- =========================================================
         SLIDE 2: 01 / 穿香痛點洞察 (Four Pain Points, Roman Numerals I–IV)
    ========================================================== -->
    <section class="slide flex flex-col justify-center px-6 md:px-14 pt-20" data-title="01 / 穿香痛點洞察">
      <div class="max-w-5xl mx-auto w-full">
        <div class="border-b border-espressoInk pb-4 mb-7 flex flex-col md:flex-row md:items-end justify-between gap-3">
          <div>
            <p class="font-editorial italic text-xs tracking-[0.26em] uppercase text-terracotta font-semibold mb-1">
              CHAPTER 01 · OLFACTORY PAIN POINTS
            </p>
            <h2 class="font-serif text-3xl sm:text-4xl font-bold text-espressoInk tracking-wide">
              01 / 穿香痛點洞察
            </h2>
          </div>
          <p class="font-serif italic text-xs sm:text-sm text-sepiaTaupe max-w-md md:text-right">
            從日常穿香的四大盲點出發，建立以氣候與場景為核心的理性篩選機制。
          </p>
        </div>

        <!-- Minimalist 2x2 Editorial Grid with Roman Numerals I–IV -->
        <div class="grid grid-cols-1 md:grid-cols-2 gap-6">
          <!-- I -->
          <article class="bg-creamLinen/80 border border-espressoInk/25 p-6 relative">
            <div class="flex items-baseline justify-between border-b border-espressoInk/15 pb-2.5 mb-3.5">
              <span class="font-editorial italic text-3xl font-bold text-terracotta">I.</span>
              <span class="font-editorial text-[11px] tracking-[0.22em] uppercase text-sepiaTaupe">CHOICE & OCCASION</span>
            </div>
            <h3 class="font-serif text-xl font-bold text-espressoInk mb-2">選擇困難與場合誤判</h3>
            <p class="retro-dropcap text-sm text-sepiaTaupe leading-relaxed">
              收藏多瓶香水卻缺乏客觀篩選標準，每日出門前僅憑直覺盲選，容易造成香氣調性與當日穿搭氛圍或社交場合產生落差。
            </p>
          </article>

          <!-- II -->
          <article class="bg-creamLinen/80 border border-espressoInk/25 p-6 relative">
            <div class="flex items-baseline justify-between border-b border-espressoInk/15 pb-2.5 mb-3.5">
              <span class="font-editorial italic text-3xl font-bold text-espressoInk">II.</span>
              <span class="font-editorial text-[11px] tracking-[0.22em] uppercase text-sepiaTaupe">CLIMATE & SILLAGE</span>
            </div>
            <h3 class="font-serif text-xl font-bold text-espressoInk mb-2">溫濕度與高擴散干擾</h3>
            <p class="retro-dropcap text-sm text-sepiaTaupe leading-relaxed">
              高溫潮濕天氣誤噴濃郁木質或琥珀調，或在教室、圖書館、面試等密閉空間選用高擴散香水，易對周遭旁人造成嗅覺壓迫。
            </p>
          </article>

          <!-- III -->
          <article class="bg-creamLinen/80 border border-espressoInk/25 p-6 relative">
            <div class="flex items-baseline justify-between border-b border-espressoInk/15 pb-2.5 mb-3.5">
              <span class="font-editorial italic text-3xl font-bold text-espressoInk">III.</span>
              <span class="font-editorial text-[11px] tracking-[0.22em] uppercase text-sepiaTaupe">SCENT MEMORY</span>
            </div>
            <h3 class="font-serif text-xl font-bold text-espressoInk mb-2">香調與持香記憶分散</h3>
            <p class="retro-dropcap text-sm text-sepiaTaupe leading-relaxed">
              各瓶香水的前中後調層次、濃度（EDT / EDP）與實際持香時長難以全數牢記，香調資料分散於不同平台與零散筆記之中。
            </p>
          </article>

          <!-- IV -->
          <article class="bg-creamLinen/80 border border-espressoInk/25 p-6 relative">
            <div class="flex items-baseline justify-between border-b border-espressoInk/15 pb-2.5 mb-3.5">
              <span class="font-editorial italic text-3xl font-bold text-terracotta">IV.</span>
              <span class="font-editorial text-[11px] tracking-[0.22em] uppercase text-sepiaTaupe">APPLICATION CONFLICT</span>
            </div>
            <h3 class="font-serif text-xl font-bold text-espressoInk mb-2">噴灑部位與氣候衝突</h3>
            <p class="retro-dropcap text-sm text-sepiaTaupe leading-relaxed">
              炎熱高溫下將香水直接噴在頸部等易出汗脈搏點，容易與汗液混合走味；乾冷冬季若未善用體溫脈搏點，香氣則難以順利擴散。
            </p>
          </article>
        </div>
      </div>
    </section>

    <!-- =========================================================
         SLIDE 3: 02 / 系統三大核心模組
    ========================================================== -->
    <section class="slide flex flex-col justify-center px-6 md:px-14 pt-20" data-title="02 / 系統三大核心模組">
      <div class="max-w-5xl mx-auto w-full">
        <div class="border-b border-espressoInk pb-4 mb-8 flex flex-col md:flex-row md:items-end justify-between gap-3">
          <div>
            <p class="font-editorial italic text-xs tracking-[0.26em] uppercase text-terracotta font-semibold mb-1">
              CHAPTER 02 · THREE CORE TABS
            </p>
            <h2 class="font-serif text-3xl sm:text-4xl font-bold text-espressoInk tracking-wide">
              02 / 系統三大核心模組
            </h2>
          </div>
          <span class="font-editorial text-xs tracking-[0.2em] uppercase text-sepiaTaupe border border-espressoInk/30 px-3 py-1 bg-creamLinen">
            WEB PROTOTYPE ARCHITECTURE
          </span>
        </div>

        <div class="grid grid-cols-1 md:grid-cols-3 gap-6">
          <!-- Tab 1: 今日推薦 -->
          <div class="bg-creamLinen border border-espressoInk/30 p-7 flex flex-col justify-between">
            <div>
              <div class="flex items-center justify-between border-b border-espressoInk/20 pb-3 mb-4">
                <span class="font-editorial italic text-lg font-bold text-terracotta">TAB 01</span>
                <span class="font-editorial text-[10px] tracking-[0.2em] uppercase text-sepiaTaupe">RECOMMENDATION</span>
              </div>
              <h3 class="font-serif text-2xl font-bold text-espressoInk mb-3">「今日推薦」</h3>
              <p class="text-sm text-sepiaTaupe leading-relaxed mb-5">
                整合氣溫、濕度、穿搭風格與出席場合條件輸入，透過可解釋評分演算法輸出 <strong class="text-espressoInk">Top 3 推薦決策</strong>、動態噴灑位置與疊香組合。
              </p>
            </div>
            <div class="pt-3 border-t border-espressoInk/15 text-xs text-espressoInk space-y-1">
              <div>• 屏東內埔即時氣象一鍵同步</div>
              <div>• 喜歡 / 普通 / 不喜歡回饋學習</div>
            </div>
          </div>

          <!-- Tab 2: 我的香水 -->
          <div class="bg-espressoInk text-archivalPaper border border-espressoInk p-7 flex flex-col justify-between shadow-md">
            <div>
              <div class="flex items-center justify-between border-b border-archivalPaper/20 pb-3 mb-4">
                <span class="font-editorial italic text-lg font-bold text-antiqueBrass">TAB 02</span>
                <span class="font-editorial text-[10px] tracking-[0.2em] uppercase text-archivalPaper/65">WARDROBE</span>
              </div>
              <h3 class="font-serif text-2xl font-bold text-archivalPaper mb-3">「我的香水」</h3>
              <p class="text-sm text-archivalPaper/80 leading-relaxed mb-5">
                個人香調庫管理介面，內建 <strong class="text-antiqueBrass">27 款經典香調搜尋自動帶入</strong>，並提供 <strong class="text-antiqueBrass">8 瓶虛構示範資料</strong>一鍵載入與清空功能。
              </p>
            </div>
            <div class="pt-3 border-t border-archivalPaper/15 text-xs text-archivalPaper/85 space-y-1">
              <div>• 完整記錄前中後調、濃度、持香與擴散</div>
              <div>• 瀏覽器 localStorage 本機儲存</div>
            </div>
          </div>

          <!-- Tab 3: 規劃 -->
          <div class="bg-creamLinen border border-espressoInk/30 p-7 flex flex-col justify-between">
            <div>
              <div class="flex items-center justify-between border-b border-espressoInk/20 pb-3 mb-4">
                <span class="font-editorial italic text-lg font-bold text-espressoInk">TAB 03</span>
                <span class="font-editorial text-[10px] tracking-[0.2em] uppercase text-sepiaTaupe">BLUEPRINT</span>
              </div>
              <h3 class="font-serif text-2xl font-bold text-espressoInk mb-3">「規劃」</h3>
              <p class="text-sm text-sepiaTaupe leading-relaxed mb-5">
                完整揭示系統設計脈絡：包含穿香痛點定義、正式版 <strong class="text-espressoInk">4 張關聯式資料表架構</strong>、加減分規則矩陣與安全用香指南。
              </p>
            </div>
            <div class="pt-3 border-t border-espressoInk/15 text-xs text-espressoInk space-y-1">
              <div>• 白箱化 0–100 分規則明細</div>
              <div>• 過敏原提醒與未來 6 項擴充藍圖</div>
            </div>
          </div>
        </div>
      </div>
    </section>

    <!-- =========================================================
         SLIDE 4: 03 / 今日推薦與即時氣象引擎
    ========================================================== -->
    <section class="slide flex flex-col justify-center px-6 md:px-14 pt-20" data-title="03 / 今日推薦與即時氣象引擎">
      <div class="max-w-5xl mx-auto w-full">
        <div class="border-b border-espressoInk pb-4 mb-7 flex flex-col md:flex-row md:items-end justify-between gap-3">
          <div>
            <p class="font-editorial italic text-xs tracking-[0.26em] uppercase text-terracotta font-semibold mb-1">
              CHAPTER 03 · REAL-TIME WEATHER & SCORING PIPELINE
            </p>
            <h2 class="font-serif text-3xl sm:text-4xl font-bold text-espressoInk tracking-wide">
              03 / 今日推薦與即時氣象引擎
            </h2>
          </div>
          <span class="font-editorial italic text-xs tracking-[0.18em] text-sepiaTaupe">
            INPUT → SCORING ENGINE → TOP 3 & FEEDBACK
          </span>
        </div>

        <div class="grid grid-cols-1 lg:grid-cols-12 gap-6 items-stretch">
          <!-- Left: Input Conditions -->
          <div class="lg:col-span-6 bg-creamLinen/90 border border-espressoInk/30 p-6 flex flex-col justify-between">
            <div>
              <div class="flex items-center justify-between border-b border-espressoInk/20 pb-2.5 mb-4">
                <span class="font-serif text-xs font-bold tracking-widest uppercase text-terracotta">STEP I · 條件參數輸入</span>
                <span class="font-editorial italic text-xs text-sepiaTaupe">Open-Meteo API</span>
              </div>

              <div class="space-y-4">
                <div class="p-3.5 bg-archivalPaper border border-espressoInk/20">
                  <h4 class="font-serif font-bold text-sm text-espressoInk mb-1">溫濕度數值與即時氣象串接</h4>
                  <p class="text-xs text-sepiaTaupe leading-relaxed">
                    支援自由調整氣溫（°C）與相對濕度（%），並內建一鍵抓取<strong class="text-espressoInk">「屏東內埔 Open-Meteo 即時氣象」</strong>，自動同步當前現地氣候。
                  </p>
                </div>

                <div class="p-3.5 bg-archivalPaper border border-espressoInk/20">
                  <h4 class="font-serif font-bold text-sm text-espressoInk mb-1.5">穿搭風格與出席場合設定</h4>
                  <div class="space-y-2 text-xs">
                    <div>
                      <span class="text-sepiaTaupe font-medium">穿搭風格：</span>
                      <span class="inline-block px-2 py-0.5 border border-antiqueBrass text-espressoInk bg-creamLinen mr-1">清冷感</span>
                      <span class="inline-block px-2 py-0.5 border border-antiqueBrass text-espressoInk bg-creamLinen">極簡黑白灰</span>
                      <span class="text-sepiaTaupe text-[11px] ml-1">等風格標籤</span>
                    </div>
                    <div>
                      <span class="text-sepiaTaupe font-medium block mb-1">出席場合：</span>
                      <div class="flex flex-wrap gap-1.5">
                        <span class="px-2 py-0.5 border border-espressoInk/30 bg-creamLinen text-espressoInk">通勤上課</span>
                        <span class="px-2 py-0.5 border border-espressoInk/30 bg-creamLinen text-espressoInk">約會</span>
                        <span class="px-2 py-0.5 border border-espressoInk/30 bg-creamLinen text-espressoInk">運動</span>
                        <span class="px-2 py-0.5 border border-espressoInk/30 bg-creamLinen text-espressoInk">面試</span>
                        <span class="px-2 py-0.5 border border-espressoInk/30 bg-creamLinen text-espressoInk">圖書館</span>
                        <span class="px-2 py-0.5 border border-espressoInk/30 bg-creamLinen text-espressoInk">戶外</span>
                      </div>
                    </div>
                  </div>
                </div>
              </div>
            </div>
          </div>

          <!-- Right: Scoring Engine -> Top 3 + Feedback Loop -->
          <div class="lg:col-span-6 bg-creamLinen/90 border border-espressoInk/30 p-6 flex flex-col justify-between">
            <div>
              <div class="flex items-center justify-between border-b border-espressoInk/20 pb-2.5 mb-4">
                <span class="font-serif text-xs font-bold tracking-widest uppercase text-espressoInk">STEP II · 推薦榜單與回饋學習</span>
                <span class="font-editorial italic text-xs text-antiqueBrass font-semibold">0–100 SCORE</span>
              </div>

              <div class="space-y-4">
                <div class="p-3.5 bg-archivalPaper border border-espressoInk/20">
                  <div class="flex items-center justify-between mb-1">
                    <h4 class="font-serif font-bold text-sm text-espressoInk">Top 3 推薦排行與逐條理由</h4>
                    <span class="font-editorial font-bold text-xs text-terracotta">RANK #1 — #3</span>
                  </div>
                  <p class="text-xs text-sepiaTaupe leading-relaxed">
                    依起始 50 分計算所有條件權重，篩選出最適合的前三名香水，並透明列出每項加減分依據，避免黑箱推薦。
                  </p>
                </div>

                <div class="p-3.5 bg-archivalPaper border border-espressoInk/20">
                  <div class="flex items-center justify-between mb-1">
                    <h4 class="font-serif font-bold text-sm text-espressoInk">三段式使用回饋閉環</h4>
                    <span class="text-[11px] font-semibold text-antiqueBrass">累計加權上限 ±20 分</span>
                  </div>
                  <p class="text-xs text-sepiaTaupe leading-relaxed mb-2.5">
                    每次推薦後皆可記錄實際穿香感受，系統將記憶同風格與同天氣的偏好權重：
                  </p>
                  <div class="grid grid-cols-3 gap-2 text-center text-xs font-serif font-semibold">
                    <div class="py-1.5 border border-espressoInk bg-creamLinen text-espressoInk">喜歡（正向加權）</div>
                    <div class="py-1.5 border border-espressoInk/30 bg-archivalPaper text-sepiaTaupe">普通（維持基準）</div>
                    <div class="py-1.5 border border-terracotta bg-creamLinen text-terracotta">不喜歡（負向扣權）</div>
                  </div>
                </div>
              </div>
            </div>
          </div>
        </div>
      </div>
    </section>

    <!-- =========================================================
         SLIDE 5: 04 / 動態噴灑部位與疊香美學
    ========================================================== -->
    <section class="slide flex flex-col justify-center px-6 md:px-14 pt-20" data-title="04 / 動態噴灑部位與疊香美學">
      <div class="max-w-5xl mx-auto w-full">
        <div class="border-b border-espressoInk pb-4 mb-8 flex flex-col md:flex-row md:items-end justify-between gap-3">
          <div>
            <p class="font-editorial italic text-xs tracking-[0.26em] uppercase text-terracotta font-semibold mb-1">
              CHAPTER 04 · APPLICATION RITUAL & LAYERING ART
            </p>
            <h2 class="font-serif text-3xl sm:text-4xl font-bold text-espressoInk tracking-wide">
              04 / 動態噴灑部位與疊香美學
            </h2>
          </div>
          <span class="font-editorial italic text-xs tracking-[0.18em] text-sepiaTaupe">
            CLIMATE-ADAPTIVE PLACEMENT & PAIRING
          </span>
        </div>

        <div class="grid grid-cols-1 md:grid-cols-2 gap-7">
          <!-- Left: Climate-Adaptive Spray Placement -->
          <div class="bg-creamLinen border border-espressoInk/30 p-7 flex flex-col justify-between">
            <div>
              <span class="font-editorial italic text-xs tracking-[0.22em] uppercase text-terracotta font-semibold block mb-1">
                PART I · ADAPTIVE SPRAY ZONES
              </span>
              <h3 class="font-serif text-2xl font-bold text-espressoInk mb-3">
                隨溫濕度調整噴灑部位
              </h3>
              <p class="text-sm text-sepiaTaupe leading-relaxed mb-5">
                結合當日氣候條件與香水擴散度，動態建議最佳著香位置，兼顧香氣表現與舒適度。
              </p>
            </div>

            <div class="space-y-3.5">
              <div class="p-4 bg-archivalPaper border-l-2 border-terracotta">
                <div class="flex items-center justify-between mb-1">
                  <span class="font-serif font-bold text-sm text-espressoInk">悶熱氣候（≥28°C 或濕度 ≥75%）</span>
                  <span class="text-[11px] font-semibold text-terracotta">避汗防走味</span>
                </div>
                <p class="text-xs text-sepiaTaupe leading-relaxed">
                  避開頸部等易大量出汗的脈搏點，改推薦噴灑於<strong class="text-espressoInk">衣擺、袖口或膝後</strong>，讓香氣隨步伐自然微幅散發。
                </p>
              </div>

              <div class="p-4 bg-archivalPaper border-l-2 border-antiqueBrass">
                <div class="flex items-center justify-between mb-1">
                  <span class="font-serif font-bold text-sm text-espressoInk">寒冷氣候（≤15°C）</span>
                  <span class="text-[11px] font-semibold text-antiqueBrass">體溫助擴散</span>
                </div>
                <p class="text-xs text-sepiaTaupe leading-relaxed">
                  建議噴灑於<strong class="text-espressoInk">手腕內側、耳後或圍巾內緣</strong>，藉由體溫溫熱喚醒木質與琥珀的深邃層次。
                </p>
              </div>
            </div>
          </div>

          <!-- Right: Layering Pairing -->
          <div class="bg-espressoInk text-archivalPaper border border-espressoInk p-7 flex flex-col justify-between">
            <div>
              <span class="font-editorial italic text-xs tracking-[0.22em] uppercase text-antiqueBrass font-semibold block mb-1">
                PART II · LAYERING PAIRING
              </span>
              <h3 class="font-serif text-2xl font-bold text-archivalPaper mb-3">
                個人香水櫃雙瓶疊香處方
              </h3>
              <p class="text-sm text-archivalPaper/80 leading-relaxed mb-5">
                系統自動掃描使用者已建檔的香水庫，尋找香調結構互補的兩款作品，提供專屬疊香比例與先後順序建議。
              </p>
            </div>

            <!-- Vintage Apothecary Layering Diagram -->
            <div class="border border-antiqueBrass/60 p-5 bg-archivalPaper/5">
              <p class="font-editorial text-[11px] tracking-[0.25em] uppercase text-antiqueBrass text-center mb-3">
                COMPLEMENTARY LAYERING STRUCTURE
              </p>
              <div class="flex items-center justify-between gap-2 text-center">
                <div class="flex-1 p-3 border border-archivalPaper/25 bg-espressoInk">
                  <span class="font-editorial italic text-[11px] text-archivalPaper/60 block mb-1">1ST LAYER · BASE</span>
                  <span class="font-serif text-sm font-bold text-archivalPaper">沉穩木質 / 麝香</span>
                </div>
                <span class="font-editorial italic text-2xl text-antiqueBrass px-1">+</span>
                <div class="flex-1 p-3 border border-archivalPaper/25 bg-espressoInk">
                  <span class="font-editorial italic text-[11px] text-archivalPaper/60 block mb-1">2ND LAYER · TOP</span>
                  <span class="font-serif text-sm font-bold text-archivalPaper">清新柑橘 / 茶香</span>
                </div>
              </div>
              <p class="text-xs text-archivalPaper/75 text-center mt-3 leading-relaxed">
                先以高持香木質調打底定錨，再疊噴柑橘或皂感調提亮前調通透度
              </p>
            </div>
          </div>
        </div>
      </div>
    </section>

    <!-- =========================================================
         SLIDE 6: 05 / 我的香水庫與資料模型
    ========================================================== -->
    <section class="slide flex flex-col justify-center px-6 md:px-14 pt-20" data-title="05 / 我的香水庫與資料模型">
      <div class="max-w-5xl mx-auto w-full">
        <div class="border-b border-espressoInk pb-4 mb-7 flex flex-col md:flex-row md:items-end justify-between gap-3">
          <div>
            <p class="font-editorial italic text-xs tracking-[0.26em] uppercase text-terracotta font-semibold mb-1">
              CHAPTER 05 · PERFUME ARCHIVE & DATA MODEL
            </p>
            <h2 class="font-serif text-3xl sm:text-4xl font-bold text-espressoInk tracking-wide">
              05 / 我的香水庫與資料模型
            </h2>
          </div>
          <span class="font-editorial text-xs tracking-[0.2em] uppercase text-sepiaTaupe border border-espressoInk/30 px-3 py-1 bg-creamLinen">
            27 BUILT-IN SCENTS · LOCALSTORAGE
          </span>
        </div>

        <div class="grid grid-cols-1 lg:grid-cols-12 gap-6">
          <!-- Left 7 Cols: Perfume Card Fields -->
          <div class="lg:col-span-7 bg-creamLinen border border-espressoInk/30 p-6 flex flex-col justify-between">
            <div>
              <div class="flex items-center justify-between mb-2">
                <span class="font-serif text-xs font-bold tracking-widest uppercase text-terracotta">STRUCTURED SCENT CARD</span>
                <span class="font-editorial italic text-xs text-sepiaTaupe">27 款內建搜尋庫自動帶入</span>
              </div>
              <h3 class="font-serif text-xl sm:text-2xl font-bold text-espressoInk mb-2.5">
                香水卡完整欄位規格
              </h3>
              <p class="text-xs sm:text-sm text-sepiaTaupe leading-relaxed mb-4">
                輸入品牌或香水關鍵字即可從 <strong class="text-espressoInk">27 款內建香調庫</strong>自動帶入完整參數，亦支援手動自訂編輯：
              </p>
            </div>

            <div class="grid grid-cols-2 sm:grid-cols-3 gap-2.5 text-xs">
              <div class="p-3 bg-archivalPaper border border-espressoInk/20">
                <span class="font-editorial italic text-[11px] text-sepiaTaupe block">IDENTITY</span>
                <strong class="font-serif text-espressoInk">品牌 + 香水名稱</strong>
              </div>
              <div class="p-3 bg-archivalPaper border border-espressoInk/20">
                <span class="font-editorial italic text-[11px] text-sepiaTaupe block">OLFACTORY FAMILY</span>
                <strong class="font-serif text-espressoInk">香調家族分類</strong>
              </div>
              <div class="p-3 bg-archivalPaper border border-espressoInk/20">
                <span class="font-editorial italic text-[11px] text-sepiaTaupe block">CONCENTRATION</span>
                <strong class="font-serif text-espressoInk">濃度（EDT / EDP）</strong>
              </div>
              <div class="p-3 bg-archivalPaper border border-espressoInk/20 col-span-2 sm:col-span-3">
                <span class="font-editorial italic text-[11px] text-sepiaTaupe block">PYRAMID NOTES</span>
                <strong class="font-serif text-espressoInk">前調（Top） / 中調（Middle） / 後調（Base）香材結構</strong>
              </div>
              <div class="p-3 bg-archivalPaper border border-espressoInk/20">
                <span class="font-editorial italic text-[11px] text-sepiaTaupe block">LONGEVITY</span>
                <strong class="font-serif text-espressoInk">持香度（1–5 級）</strong>
              </div>
              <div class="p-3 bg-archivalPaper border border-espressoInk/20">
                <span class="font-editorial italic text-[11px] text-sepiaTaupe block">SILLAGE</span>
                <strong class="font-serif text-espressoInk">擴散度（1–5 級）</strong>
              </div>
              <div class="p-3 bg-archivalPaper border border-espressoInk/20 col-span-2 sm:col-span-1">
                <span class="font-editorial italic text-[11px] text-sepiaTaupe block">OCCASIONS</span>
                <strong class="font-serif text-espressoInk">適合場合複選標籤</strong>
              </div>
            </div>
          </div>

          <!-- Right 5 Cols: localStorage & Demo Data Controls -->
          <div class="lg:col-span-5 flex flex-col justify-between gap-5">
            <div class="bg-creamLinen border border-espressoInk/30 p-6 flex-1 flex flex-col justify-between">
              <div>
                <span class="font-editorial italic text-2xl font-bold text-antiqueBrass block mb-1.5">8 Demo Fragrances</span>
                <h3 class="font-serif text-lg font-bold text-espressoInk mb-2">一鍵載入示範資料 / 清空機制</h3>
                <p class="text-xs text-sepiaTaupe leading-relaxed">
                  內建 <strong class="text-espressoInk">8 瓶虛構示範香水</strong>（不代表任何真實品牌），涵蓋多種香調與擴散等級，方便課堂報告或初次體驗時一鍵載入測試，亦可隨時清空重建個人清單。
                </p>
              </div>
              <div class="mt-4 pt-3 border-t border-espressoInk/15 flex items-center gap-2 text-xs font-serif">
                <span class="px-3 py-1 bg-espressoInk text-archivalPaper">載入示範資料</span>
                <span class="px-3 py-1 border border-espressoInk text-espressoInk">清空香水庫</span>
              </div>
            </div>

            <div class="bg-creamLinen border border-espressoInk/30 p-6 flex-1 flex flex-col justify-between">
              <div>
                <span class="font-editorial italic text-xl font-bold text-terracotta block mb-1.5">Browser localStorage</span>
                <h3 class="font-serif text-lg font-bold text-espressoInk mb-2">免登入本機持久化儲存</h3>
                <p class="text-xs text-sepiaTaupe leading-relaxed">
                  所有香水卡建檔資料與評價回饋紀錄皆直接儲存於使用者瀏覽器 <code class="font-mono text-espressoInk">localStorage</code> 中，兼顧資料隱私與離線讀取速度。
                </p>
              </div>
            </div>
          </div>
        </div>
      </div>
    </section>

    <!-- =========================================================
         SLIDE 7: 06 / 透明加減分規則與資料庫架構
    ========================================================== -->
    <section class="slide flex flex-col justify-center px-6 md:px-14 pt-20" data-title="06 / 透明加減分規則與資料庫架構">
      <div class="max-w-5xl mx-auto w-full">
        <div class="border-b border-espressoInk pb-3 mb-6 flex flex-col md:flex-row md:items-end justify-between gap-2">
          <div>
            <p class="font-editorial italic text-xs tracking-[0.26em] uppercase text-terracotta font-semibold mb-1">
              CHAPTER 06 · SCORING MATRIX & PRODUCTION ERD
            </p>
            <h2 class="font-serif text-3xl sm:text-4xl font-bold text-espressoInk tracking-wide">
              06 / 透明加減分規則與資料庫架構
            </h2>
          </div>
          <span class="font-editorial text-xs tracking-[0.18em] uppercase bg-espressoInk text-archivalPaper px-3 py-1">
            BASE: 50 PTS · RANGE [0–100]
          </span>
        </div>

        <div class="grid grid-cols-1 lg:grid-cols-12 gap-6">
          <!-- Left 7 Cols: Base 50 pts [0-100] Rule Matrix -->
          <div class="lg:col-span-7 bg-creamLinen border border-espressoInk/30 p-5">
            <div class="flex items-center justify-between mb-2.5">
              <h3 class="font-serif text-base sm:text-lg font-bold text-espressoInk">加減分規則矩陣（起始 50 分，限制 0–100）</h3>
            </div>

            <div class="overflow-x-auto">
              <table class="w-full text-left border-collapse text-xs">
                <thead>
                  <tr class="border-b border-espressoInk text-espressoInk font-serif">
                    <th class="py-2 pr-2 font-bold w-28">評估維度</th>
                    <th class="py-2 font-bold">加減分權重明細</th>
                  </tr>
                </thead>
                <tbody class="divide-y divide-espressoInk/15">
                  <tr>
                    <td class="py-2 pr-2 font-bold text-espressoInk align-top">
                      悶熱氣候<br/>
                      <span class="text-[10px] font-normal text-sepiaTaupe">≥28°C 或濕度≥75%</span>
                    </td>
                    <td class="py-2 text-sepiaTaupe leading-relaxed">
                      柑橘/皂感/水感 <strong class="text-emerald-800">+15</strong>、EDT <strong class="text-emerald-800">+8</strong>；木質/琥珀 <strong class="text-terracotta">−15</strong>、高擴散 <strong class="text-terracotta">−8</strong>、濃郁款式 <strong class="text-terracotta">−4</strong>
                    </td>
                  </tr>
                  <tr>
                    <td class="py-2 pr-2 font-bold text-espressoInk align-top">
                      寒冷氣候<br/>
                      <span class="text-[10px] font-normal text-sepiaTaupe">≤15°C</span>
                    </td>
                    <td class="py-2 text-sepiaTaupe leading-relaxed">
                      木質/琥珀 <strong class="text-emerald-800">+15</strong>（濕冷再 <strong class="text-emerald-800">+10</strong>）、高持香 <strong class="text-emerald-800">+8</strong>；極清淡款式 <strong class="text-terracotta">−6</strong>
                    </td>
                  </tr>
                  <tr>
                    <td class="py-2 pr-2 font-bold text-espressoInk align-top">
                      穿搭與場合
                    </td>
                    <td class="py-2 text-sepiaTaupe leading-relaxed">
                      穿搭風格契合 <strong class="text-emerald-800">+12</strong>；場合標籤適配加分，若上課/面試/圖書館選用高擴散則重扣 <strong class="text-terracotta">−15</strong>
                    </td>
                  </tr>
                  <tr>
                    <td class="py-2 pr-2 font-bold text-espressoInk align-top">
                      個人回饋加權
                    </td>
                    <td class="py-2 text-sepiaTaupe leading-relaxed">
                      依歷史「喜歡 / 不喜歡」紀錄調整同風格與同天氣權重（單瓶累計上限 <strong class="text-espressoInk">±20 分</strong>）
                    </td>
                  </tr>
                </tbody>
              </table>
            </div>
          </div>

          <!-- Right 5 Cols: Production 4-table ERD Schema -->
          <div class="lg:col-span-5 flex flex-col justify-between gap-2.5">
            <div class="flex items-center justify-between">
              <h3 class="font-serif text-base sm:text-lg font-bold text-espressoInk">正式版 4 大資料表架構</h3>
              <span class="font-editorial italic text-xs font-semibold text-terracotta">RELATIONAL ERD</span>
            </div>

            <div class="p-3 bg-creamLinen border border-espressoInk/30">
              <div class="flex items-center justify-between mb-0.5">
                <code class="font-mono text-xs font-bold text-terracotta">1. perfumes</code>
                <span class="text-[11px] font-serif font-semibold text-espressoInk">香水主檔資料表</span>
              </div>
              <p class="text-[11px] text-sepiaTaupe">儲存品牌名稱、香調家族、前中後調、濃度、持香/擴散度與場合標籤</p>
            </div>

            <div class="p-3 bg-creamLinen border border-espressoInk/30">
              <div class="flex items-center justify-between mb-0.5">
                <code class="font-mono text-xs font-bold text-espressoInk">2. conditions</code>
                <span class="text-[11px] font-serif font-semibold text-espressoInk">每日情境條件表</span>
              </div>
              <p class="text-[11px] text-sepiaTaupe">記錄查詢當下之氣溫、濕度來源（手動/API）、穿搭風格與場合</p>
            </div>

            <div class="p-3 bg-creamLinen border border-espressoInk/30">
              <div class="flex items-center justify-between mb-0.5">
                <code class="font-mono text-xs font-bold text-espressoInk">3. recommendations</code>
                <span class="text-[11px] font-serif font-semibold text-espressoInk">推薦運算結果表</span>
              </div>
              <p class="text-[11px] text-sepiaTaupe">關聯條件與香水，保存名次、總分、加減分明細、噴灑部位與疊香</p>
            </div>

            <div class="p-3 bg-creamLinen border border-espressoInk/30">
              <div class="flex items-center justify-between mb-0.5">
                <code class="font-mono text-xs font-bold text-antiqueBrass">4. feedback</code>
                <span class="text-[11px] font-serif font-semibold text-espressoInk">使用評價回饋表</span>
              </div>
              <p class="text-[11px] text-sepiaTaupe">記錄喜歡/普通/不喜歡回饋，作為個人化偏好權重學習之依據</p>
            </div>
          </div>
        </div>
      </div>
    </section>

    <!-- =========================================================
         SLIDE 8: 07 / 安全提醒與未來演進藍圖
    ========================================================== -->
    <section class="slide flex flex-col justify-center px-6 md:px-14 pt-20" data-title="07 / 安全提醒與未來演進藍圖">
      <div class="max-w-5xl mx-auto w-full">
        <div class="border-b border-espressoInk pb-3 mb-6 flex flex-col md:flex-row md:items-end justify-between gap-2">
          <div>
            <p class="font-editorial italic text-xs tracking-[0.26em] uppercase text-terracotta font-semibold mb-1">
              CHAPTER 07 · SAFETY GUIDELINES & FUTURE ROADMAP
            </p>
            <h2 class="font-serif text-3xl sm:text-4xl font-bold text-espressoInk tracking-wide">
              07 / 安全提醒與未來演進藍圖
            </h2>
          </div>
          <span class="font-editorial italic text-xs tracking-[0.18em] text-sepiaTaupe">
            RESPONSIBLE WEARING & NEXT EVOLUTION
          </span>
        </div>

        <div class="grid grid-cols-1 lg:grid-cols-12 gap-6">
          <!-- Left 6 Cols: 5 Safety & Allergy Guidelines -->
          <div class="lg:col-span-6 bg-creamLinen border border-espressoInk/30 p-5 flex flex-col justify-between">
            <div>
              <div class="flex items-center justify-between border-b border-espressoInk/20 pb-2 mb-3.5">
                <h3 class="font-serif text-lg font-bold text-espressoInk">五項安全用香與禮儀提醒</h3>
                <span class="font-editorial italic text-xs text-terracotta font-semibold">SAFETY FIRST</span>
              </div>

              <ul class="space-y-2.5 text-xs leading-relaxed">
                <li class="p-2.5 bg-archivalPaper border-l-2 border-terracotta">
                  <strong class="font-serif text-espressoInk">1. 敏感肌貼膚測試：</strong>
                  <span class="text-sepiaTaupe">異位性皮膚炎或敏感肌者建議噴於衣物內側或髮尾，首次使用前先於手肘內側做 24 小時測試。</span>
                </li>
                <li class="p-2.5 bg-archivalPaper border-l-2 border-antiqueBrass">
                  <strong class="font-serif text-espressoInk">2. 致敏香料成分標示：</strong>
                  <span class="text-sepiaTaupe">留意成分表中的檸檬烯（Limonene）、芳樟醇（Linalool）等常見香精致敏原。</span>
                </li>
                <li class="p-2.5 bg-archivalPaper border-l-2 border-antiqueBrass">
                  <strong class="font-serif text-espressoInk">3. 柑橘精油光敏反應：</strong>
                  <span class="text-sepiaTaupe">含天然柑橘類精油之香氛，強烈日曬前避免直接噴灑於曝曬皮膚以防光敏性色素沉澱。</span>
                </li>
                <li class="p-2.5 bg-archivalPaper border-l-2 border-espressoInk">
                  <strong class="font-serif text-espressoInk">4. 密閉空間嗅覺禮儀：</strong>
                  <span class="text-sepiaTaupe">教室、圖書館若有氣喘或氣味敏感者在場，以「不噴或僅按壓 1 下」為最高原則。</span>
                </li>
                <li class="p-2.5 bg-archivalPaper border-l-2 border-terracotta">
                  <strong class="font-serif text-terracotta">5. 非醫療聲明：</strong>
                  <span class="text-sepiaTaupe">本系統僅供日常香氣搭配與生活風格參考，不構成任何皮膚科或醫療診斷建議。</span>
                </li>
              </ul>
            </div>
          </div>

          <!-- Right 6 Cols: 6 Future Extensions -->
          <div class="lg:col-span-6 bg-espressoInk text-archivalPaper border border-espressoInk p-5 flex flex-col justify-between">
            <div>
              <div class="flex items-center justify-between border-b border-archivalPaper/20 pb-2 mb-3.5">
                <h3 class="font-serif text-lg font-bold text-archivalPaper">六項未來演進藍圖</h3>
                <span class="font-editorial italic text-xs text-antiqueBrass font-semibold">6 EXTENSIONS</span>
              </div>

              <div class="grid grid-cols-1 sm:grid-cols-2 gap-2.5 text-xs">
                <div class="p-3 border border-archivalPaper/20 bg-archivalPaper/5">
                  <span class="font-editorial italic text-[11px] text-antiqueBrass block">01 · WEATHER PUSH</span>
                  <strong class="font-serif text-archivalPaper block mt-0.5">中央氣象署定位推播</strong>
                  <p class="text-[11px] text-archivalPaper/70 mt-1">依所在鄉鎮即時天氣自動發送晨間選香提醒。</p>
                </div>

                <div class="p-3 border border-archivalPaper/20 bg-archivalPaper/5">
                  <span class="font-editorial italic text-[11px] text-antiqueBrass block">02 · ARCHIVE EXPANSION</span>
                  <strong class="font-serif text-archivalPaper block mt-0.5">擴充官方對照香調庫</strong>
                  <p class="text-[11px] text-archivalPaper/70 mt-1">持續擴充超越 27 款的沙龍與經典香調資料庫。</p>
                </div>

                <div class="p-3 border border-archivalPaper/20 bg-archivalPaper/5">
                  <span class="font-editorial italic text-[11px] text-antiqueBrass block">03 · AI PROMPT ENTRY</span>
                  <strong class="font-serif text-archivalPaper block mt-0.5">AI 一句話自動建卡</strong>
                  <p class="text-[11px] text-archivalPaper/70 mt-1">輸入自然語言描述即可自動解析前中後調與濃度。</p>
                </div>

                <div class="p-3 border border-archivalPaper/20 bg-archivalPaper/5">
                  <span class="font-editorial italic text-[11px] text-antiqueBrass block">04 · BOX OCR SCAN</span>
                  <strong class="font-serif text-archivalPaper block mt-0.5">外盒 OCR 辨識過敏原</strong>
                  <p class="text-[11px] text-archivalPaper/70 mt-1">拍攝外盒成分表自動辨識名稱並標記致敏成分。</p>
                </div>

                <div class="p-3 border border-archivalPaper/20 bg-archivalPaper/5">
                  <span class="font-editorial italic text-[11px] text-antiqueBrass block">05 · CALENDAR SYNC</span>
                  <strong class="font-serif text-archivalPaper block mt-0.5">行事曆行程串接</strong>
                  <p class="text-[11px] text-archivalPaper/70 mt-1">面試或約會前一日自動預先匹配最佳場合香氛。</p>
                </div>

                <div class="p-3 border border-archivalPaper/20 bg-archivalPaper/5">
                  <span class="font-editorial italic text-[11px] text-antiqueBrass block">06 · PERSONALIZED ML</span>
                  <strong class="font-serif text-archivalPaper block mt-0.5">個人化機器學習模型</strong>
                  <p class="text-[11px] text-archivalPaper/70 mt-1">累積長期回饋樣本後動態訓練專屬個人嗅覺權重。</p>
                </div>
              </div>
            </div>
          </div>
        </div>
      </div>
    </section>

  </main>

  <!-- Clickable Index Drawer ("目錄") -->
  <div id="index-drawer" class="hidden fixed bottom-16 left-1/2 -translate-x-1/2 z-40 w-72 sm:w-80 bg-archivalPaper border border-espressoInk shadow-xl">
    <div class="px-4 py-2.5 bg-espressoInk text-archivalPaper flex items-center justify-between">
      <span class="font-serif text-xs tracking-[0.2em] font-semibold">專刊目錄 · INDEX</span>
      <button id="close-index-btn" class="text-xs text-archivalPaper hover:text-antiqueBrass px-1.5">✕</button>
    </div>
    <ul id="index-list" class="max-h-72 overflow-y-auto divide-y divide-espressoInk/15 text-xs">
      <!-- Populated by JS -->
    </ul>
  </div>

  <!-- Minimalist Editorial Bottom Pagination Bar -->
  <nav class="fixed bottom-4 left-1/2 -translate-x-1/2 z-30 bg-archivalPaper/95 backdrop-blur-sm border border-espressoInk px-3 sm:px-5 py-1.5 shadow-sm flex items-center gap-2.5 sm:gap-3.5">
    <button id="prev-btn" aria-label="上一頁"
            class="px-2 py-1 text-espressoInk hover:bg-espressoInk hover:text-archivalPaper disabled:opacity-25 disabled:pointer-events-none transition-colors text-xs font-serif">
      ←
    </button>

    <button id="index-trigger" class="flex items-center gap-2 px-2 py-1 hover:bg-creamLinen transition-colors">
      <span id="slide-counter" class="font-editorial font-bold text-sm tracking-[0.18em] text-espressoInk">01 / 08</span>
      <span class="font-serif text-xs text-terracotta border-l border-espressoInk/25 pl-2">目錄 ▾</span>
    </button>

    <button id="next-btn" aria-label="下一頁"
            class="px-2 py-1 text-espressoInk hover:bg-espressoInk hover:text-archivalPaper disabled:opacity-25 disabled:pointer-events-none transition-colors text-xs font-serif">
      →
    </button>

    <div class="h-3.5 w-[1px] bg-espressoInk/25"></div>

    <button id="overview-btn" class="px-2.5 py-1 font-serif text-xs tracking-widest text-espressoInk hover:bg-espressoInk hover:text-archivalPaper transition-colors">
      全覽
    </button>
  </nav>

  <script>
    (function () {
      const slides = Array.from(document.querySelectorAll('.slide'));
      const totalSlides = slides.length;
      let currentIndex = 0;
      let isOverview = false;

      const headerFolio = document.getElementById('header-folio');
      const prevBtn = document.getElementById('prev-btn');
      const nextBtn = document.getElementById('next-btn');
      const slideCounter = document.getElementById('slide-counter');
      const overviewBtn = document.getElementById('overview-btn');
      const indexTrigger = document.getElementById('index-trigger');
      const indexDrawer = document.getElementById('index-drawer');
      const indexList = document.getElementById('index-list');
      const closeIndexBtn = document.getElementById('close-index-btn');
      const enterIssueBtn = document.getElementById('enter-issue-btn');

      const pad = (n) => String(n).padStart(2, '0');

      // Build Clickable Index Drawer
      slides.forEach((slide, idx) => {
        const title = slide.getAttribute('data-title') || `PAGE ${pad(idx + 1)}`;
        const li = document.createElement('li');
        const btn = document.createElement('button');
        btn.className = 'w-full text-left px-4 py-2.5 hover:bg-creamLinen transition-colors flex items-center justify-between text-espressoInk font-serif';
        btn.innerHTML = `<span>${title}</span><span class="font-editorial italic text-sepiaTaupe">P.${pad(idx + 1)}</span>`;
        btn.addEventListener('click', () => {
          goToSlide(idx);
          indexDrawer.classList.add('hidden');
        });
        li.appendChild(btn);
        indexList.appendChild(li);

        slide.addEventListener('click', () => {
          if (isOverview) {
            toggleOverview(false);
            goToSlide(idx);
          }
        });
      });

      function updateUI() {
        slides.forEach((slide, idx) => {
          slide.classList.toggle('active', idx === currentIndex);
          slide.classList.toggle('active-thumb', idx === currentIndex);
          if (idx === currentIndex) {
            slide.scrollTop = 0;
          }
        });

        headerFolio.textContent = `EDITION NO. 01 · P. ${pad(currentIndex + 1)}`;
        slideCounter.textContent = `${pad(currentIndex + 1)} / ${pad(totalSlides)}`;
        prevBtn.disabled = currentIndex === 0;
        nextBtn.disabled = currentIndex === totalSlides - 1;
      }

      function goToSlide(index) {
        if (index < 0 || index >= totalSlides) return;
        currentIndex = index;
        updateUI();
      }

      function toggleOverview(forceState) {
        isOverview = typeof forceState === 'boolean' ? forceState : !isOverview;
        document.body.classList.toggle('overview-mode', isOverview);
        overviewBtn.classList.toggle('bg-espressoInk', isOverview);
        overviewBtn.classList.toggle('text-archivalPaper', isOverview);
        indexDrawer.classList.add('hidden');
        updateUI();
      }

      if (enterIssueBtn) {
        enterIssueBtn.addEventListener('click', () => goToSlide(1));
      }
      prevBtn.addEventListener('click', () => goToSlide(currentIndex - 1));
      nextBtn.addEventListener('click', () => goToSlide(currentIndex + 1));
      overviewBtn.addEventListener('click', () => toggleOverview());

      indexTrigger.addEventListener('click', (e) => {
        e.stopPropagation();
        indexDrawer.classList.toggle('hidden');
      });

      closeIndexBtn.addEventListener('click', () => {
        indexDrawer.classList.add('hidden');
      });

      document.addEventListener('click', (e) => {
        if (!indexDrawer.contains(e.target) && !indexTrigger.contains(e.target)) {
          indexDrawer.classList.add('hidden');
        }
      });

      // Keyboard Shortcuts (ArrowLeft, ArrowRight, Space, Escape)
      document.addEventListener('keydown', (e) => {
        if (e.key === 'Escape') {
          if (!indexDrawer.classList.contains('hidden')) {
            indexDrawer.classList.add('hidden');
          } else {
            toggleOverview();
          }
          return;
        }

        if (isOverview) return;

        if (e.key === 'ArrowRight' || e.key === ' ') {
          if (e.target.tagName !== 'BUTTON' && e.target.tagName !== 'A') {
            e.preventDefault();
          }
          goToSlide(currentIndex + 1);
        } else if (e.key === 'ArrowLeft') {
          goToSlide(currentIndex - 1);
        }
      });

      // Touch Swipe Support for iPad / Mobile
      let touchStartX = 0;
      let touchStartY = 0;

      document.addEventListener('touchstart', (e) => {
        if (e.touches.length === 1) {
          touchStartX = e.touches[0].clientX;
          touchStartY = e.touches[0].clientY;
        }
      }, { passive: true });

      document.addEventListener('touchend', (e) => {
        if (isOverview || e.changedTouches.length !== 1) return;
        const deltaX = e.changedTouches[0].clientX - touchStartX;
        const deltaY = e.changedTouches[0].clientY - touchStartY;

        if (Math.abs(deltaX) > 55 && Math.abs(deltaX) > Math.abs(deltaY) * 1.4) {
          if (deltaX < 0) {
            goToSlide(currentIndex + 1);
          } else {
            goToSlide(currentIndex - 1);
          }
        }
      }, { passive: true });

      updateUI();
    })();
  </script>
</body>
</html>