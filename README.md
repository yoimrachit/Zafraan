<!DOCTYPE html>
<html lang="en">
<head>
  <meta charset="UTF-8" />
  <meta name="viewport" content="width=device-width, initial-scale=1.0" />
  <title>Zafraan — Pure Kashmiri Harvest</title>
  <link rel="preconnect" href="https://fonts.googleapis.com">
  <link rel="preconnect" href="https://fonts.gstatic.com" crossorigin>
  <link href="https://fonts.googleapis.com/css2?family=Cormorant+Garamond:ital,wght@0,500;0,600;0,700;1,400;1,600&family=Plus+Jakarta+Sans:wght@300;400;500;600&display=swap" rel="stylesheet">
  <style>
    :root {
      --bg-cream: #FAF6F0;
      --bg-parchment: #F2EAE0;
      --bg-deep: #17120E;
      --bg-deep-card: #221B15;
      --ink-dark: #1A1410;
      --ink-muted: #5C5147;
      --ink-light: #F7F2EA;
      --gold: #C49A45;
      --gold-light: #DFBC6E;
      --saffron: #B84322;
      --border-subtle: rgba(26, 20, 16, 0.12);
      --border-gold: rgba(196, 154, 69, 0.35);
      --shadow-soft: 0 14px 36px rgba(23, 18, 14, 0.07);
      --shadow-lift: 0 22px 48px rgba(23, 18, 14, 0.14);
      --radius: 16px;
      --transition: all 0.3s cubic-bezier(0.22, 1, 0.36, 1);
    }

    * {
      box-sizing: border-box;
      margin: 0;
      padding: 0;
    }

    html {
      scroll-behavior: smooth;
    }

    body {
      font-family: 'Plus Jakarta Sans', -apple-system, BlinkMacSystemFont, sans-serif;
      background-color: var(--bg-cream);
      color: var(--ink-dark);
      line-height: 1.65;
      -webkit-font-smoothing: antialiased;
    }

    h1, h2, h3, .serif {
      font-family: 'Cormorant Garamond', Georgia, serif;
      font-weight: 600;
      letter-spacing: -0.01em;
    }

    a {
      color: inherit;
      text-decoration: none;
    }

    .container {
      width: min(1180px, 92%);
      margin: 0 auto;
    }

    .top-strip {
      background: var(--bg-deep);
      color: var(--ink-light);
      text-align: center;
      padding: 9px 16px;
      font-size: 0.78rem;
      letter-spacing: 0.12em;
      text-transform: uppercase;
      border-bottom: 1px solid var(--border-gold);
    }

    .top-strip span {
      color: var(--gold-light);
      font-weight: 600;
    }

    header {
      position: sticky;
      top: 0;
      z-index: 100;
      background: rgba(250, 246, 240, 0.92);
      backdrop-filter: blur(12px);
      border-bottom: 1px solid var(--border-subtle);
    }

    .nav-wrap {
      display: flex;
      align-items: center;
      justify-content: space-between;
      padding: 14px 0;
      gap: 20px;
    }

    .brand-logo {
      display: flex;
      align-items: center;
      gap: 12px;
    }

    .brand-logo svg {
      width: 46px;
      height: 46px;
      flex-shrink: 0;
    }

    .brand-name {
      font-family: 'Cormorant Garamond', serif;
      font-size: 1.85rem;
      font-weight: 700;
      letter-spacing: 0.06em;
      line-height: 1;
      color: var(--ink-dark);
    }

    .brand-tag {
      font-size: 0.68rem;
      text-transform: uppercase;
      letter-spacing: 0.2em;
      color: var(--gold);
      font-weight: 600;
      margin-top: 3px;
    }

    nav ul {
      list-style: none;
      display: flex;
      align-items: center;
      gap: 28px;
      font-size: 0.9rem;
      font-weight: 500;
    }

    nav a {
      position: relative;
      padding-bottom: 4px;
      transition: color 0.2s ease;
    }

    nav a::after {
      content: "";
      position: absolute;
      left: 0;
      bottom: 0;
      width: 0;
      height: 1.5px;
      background: var(--gold);
      transition: width 0.25s ease;
    }

    nav a:hover {
      color: var(--saffron);
    }

    nav a:hover::after {
      width: 100%;
    }

    .nav-cta {
      background: var(--bg-deep);
      color: var(--ink-light);
      padding: 10px 20px;
      border-radius: 999px;
      font-size: 0.84rem;
      font-weight: 500;
      border: 1px solid var(--gold);
      cursor: pointer;
      transition: var(--transition);
    }

    .nav-cta:hover {
      background: var(--gold);
      color: var(--bg-deep);
    }

    .hero {
      position: relative;
      min-height: 76vh;
      display: flex;
      align-items: center;
      background:
        radial-gradient(circle at 82% 35%, rgba(196, 154, 69, 0.22), transparent 45%),
        linear-gradient(120deg, #15100C 0%, #241A13 55%, #16110D 100%);
      color: var(--ink-light);
      padding: 72px 0;
      border-bottom: 1px solid var(--border-gold);
    }

    .hero-content {
      max-width: 660px;
    }

    .eyebrow {
      display: inline-flex;
      align-items: center;
      gap: 8px;
      font-size: 0.78rem;
      text-transform: uppercase;
      letter-spacing: 0.2em;
      color: var(--gold-light);
      font-weight: 600;
      margin-bottom: 18px;
    }

    .hero h1 {
      font-size: clamp(2.8rem, 6vw, 4.7rem);
      line-height: 1.04;
      margin-bottom: 20px;
      color: #FFFDF9;
    }

    .hero h1 em {
      color: var(--gold-light);
      font-style: italic;
    }

    .hero p {
      font-size: 1.05rem;
      color: rgba(247, 242, 234, 0.88);
      max-width: 560px;
      margin-bottom: 30px;
      font-weight: 300;
    }

    .hero-actions {
      display: flex;
      flex-wrap: wrap;
      gap: 14px;
    }

    .btn-primary {
      background: linear-gradient(135deg, var(--gold-light), var(--gold));
      color: var(--bg-deep);
      border: none;
      padding: 14px 28px;
      border-radius: 999px;
      font-weight: 600;
      font-size: 0.92rem;
      letter-spacing: 0.03em;
      cursor: pointer;
      transition: var(--transition);
      box-shadow: 0 10px 24px rgba(196, 154, 69, 0.28);
    }

    .btn-primary:hover {
      transform: translateY(-2px);
      box-shadow: 0 14px 30px rgba(196, 154, 69, 0.42);
    }

    .btn-secondary {
      background: rgba(255, 255, 255, 0.08);
      color: var(--ink-light);
      border: 1px solid rgba(255, 255, 255, 0.35);
      padding: 14px 26px;
      border-radius: 999px;
      font-weight: 500;
      font-size: 0.92rem;
      cursor: pointer;
      transition: var(--transition);
    }

    .btn-secondary:hover {
      background: rgba(255, 255, 255, 0.16);
      border-color: var(--gold-light);
    }

    .purity-strip {
      background: var(--bg-parchment);
      border-top: 1px solid var(--border-subtle);
      border-bottom: 1px solid var(--border-subtle);
      padding: 26px 0;
    }

    .purity-grid {
      display: grid;
      grid-template-columns: repeat(4, 1fr);
      gap: 20px;
    }

    .purity-item {
      display: flex;
      align-items: center;
      gap: 12px;
    }

    .purity-badge {
      width: 42px;
      height: 42px;
      border-radius: 50%;
      background: var(--bg-deep);
      color: var(--gold-light);
      display: grid;
      place-items: center;
      font-family: 'Cormorant Garamond', serif;
      font-weight: 700;
      font-size: 1.1rem;
      flex-shrink: 0;
    }

    .purity-item strong {
      display: block;
      font-size: 0.92rem;
      color: var(--ink-dark);
    }

    .purity-item span {
      font-size: 0.8rem;
      color: var(--ink-muted);
    }

    section {
      padding: 88px 0;
    }

    .section-header {
      text-align: center;
      max-width: 660px;
      margin: 0 auto 52px;
    }

    .section-header h2 {
      font-size: clamp(2.1rem, 4vw, 3.1rem);
      line-height: 1.12;
      margin-bottom: 12px;
    }

    .section-header p {
      color: var(--ink-muted);
      font-size: 0.98rem;
    }

    .gold-divider {
      width: 68px;
      height: 2px;
      background: linear-gradient(90deg, transparent, var(--gold), transparent);
      margin: 14px auto 0;
    }

    .products-grid {
      display: grid;
      grid-template-columns: repeat(3, 1fr);
      gap: 28px;
    }

    .product-card {
      background: #FFFDF9;
      border: 1px solid var(--border-subtle);
      border-radius: var(--radius);
      overflow: hidden;
      display: flex;
      flex-direction: column;
      box-shadow: var(--shadow-soft);
      transition: var(--transition);
    }

    .product-card:hover {
      transform: translateY(-6px);
      box-shadow: var(--shadow-lift);
      border-color: var(--border-gold);
    }

    .product-img-wrap {
      position: relative;
      height: 220px;
      background: linear-gradient(145deg, #241A13 0%, #16110D 100%);
      border-bottom: 1px solid var(--border-gold);
      overflow: hidden;
    }

    .product-img-wrap img {
      width: 100%;
      height: 100%;
      object-fit: cover;
      display: block;
    }

    .origin-tag {
      position: absolute;
      top: 14px;
      left: 14px;
      z-index: 2;
      background: rgba(23, 18, 14, 0.82);
      border: 1px solid var(--border-gold);
      color: var(--gold-light);
      font-size: 0.72rem;
      letter-spacing: 0.12em;
      text-transform: uppercase;
      padding: 5px 11px;
      border-radius: 999px;
      font-weight: 600;
    }

    .product-body {
      padding: 24px;
      display: flex;
      flex-direction: column;
      flex: 1;
    }

    .product-title {
      font-size: 1.65rem;
      line-height: 1.15;
      margin-bottom: 8px;
    }

    .product-desc {
      font-size: 0.9rem;
      color: var(--ink-muted);
      margin-bottom: 18px;
      flex: 1;
    }

    .price-row {
      display: flex;
      align-items: baseline;
      justify-content: space-between;
      padding-top: 14px;
      border-top: 1px dashed var(--border-subtle);
      margin-bottom: 18px;
    }

    .price-amount {
      font-family: 'Cormorant Garamond', serif;
      font-size: 1.85rem;
      font-weight: 700;
      color: var(--saffron);
    }

    .price-unit {
      font-size: 0.84rem;
      color: var(--ink-muted);
      font-weight: 500;
    }

    .purchase-btn {
      width: 100%;
      padding: 13px 20px;
      border-radius: 10px;
      border: 1px solid var(--bg-deep);
      background: var(--bg-deep);
      color: var(--ink-light);
      font-weight: 600;
      font-size: 0.92rem;
      letter-spacing: 0.04em;
      text-transform: uppercase;
      cursor: pointer;
      transition: var(--transition);
    }

    .purchase-btn:hover {
      background: var(--saffron);
      border-color: var(--saffron);
      color: #fff;
    }

    .story-section {
      background: var(--bg-parchment);
      border-top: 1px solid var(--border-subtle);
      border-bottom: 1px solid var(--border-subtle);
    }

    .story-grid {
      display: grid;
      grid-template-columns: 1fr;
      max-width: 820px;
      margin: 0 auto;
    }

    .story-text h2 {
      font-size: clamp(2.1rem, 3.8vw, 3rem);
      line-height: 1.12;
      margin-bottom: 18px;
    }

    .story-text p {
      color: var(--ink-muted);
      margin-bottom: 16px;
      font-size: 0.98rem;
    }

    .story-quote-banner {
      background: var(--bg-deep);
      color: var(--gold-light);
      padding: 18px 22px;
      border-radius: 12px;
      border-left: 4px solid var(--gold);
      font-family: 'Cormorant Garamond', serif;
      font-style: italic;
      font-size: 1.3rem;
      margin: 20px 0;
    }

    .story-highlights {
      display: grid;
      grid-template-columns: repeat(2, 1fr);
      gap: 16px;
      margin-top: 22px;
    }

    .highlight-box {
      background: #FFFDF9;
      padding: 18px;
      border-radius: 12px;
      border: 1px solid var(--border-subtle);
    }

    .highlight-box strong {
      display: block;
      font-family: 'Cormorant Garamond', serif;
      font-size: 1.5rem;
      color: var(--saffron);
    }

    .highlight-box span {
      font-size: 0.84rem;
      color: var(--ink-muted);
    }

    .quotes-section {
      background: var(--bg-deep);
      color: var(--ink-light);
    }

    .quotes-section .section-header p {
      color: rgba(247, 242, 234, 0.72);
    }

    .quotes-grid {
      display: grid;
      grid-template-columns: repeat(2, 1fr);
      gap: 24px;
    }

    .quote-card {
      background: var(--bg-deep-card);
      border: 1px solid var(--border-gold);
      border-radius: var(--radius);
      padding: 30px;
    }

    .quote-mark {
      font-family: 'Cormorant Garamond', serif;
      font-size: 3.4rem;
      line-height: 0.6;
      color: var(--gold);
      margin-bottom: 12px;
    }

    .quote-card blockquote {
      font-family: 'Cormorant Garamond', serif;
      font-style: italic;
      font-size: 1.45rem;
      line-height: 1.38;
      color: #FFFDF9;
      margin-bottom: 14px;
    }

    .quote-card cite {
      font-style: normal;
      font-size: 0.78rem;
      letter-spacing: 0.14em;
      text-transform: uppercase;
      color: var(--gold-light);
    }

    .contact-grid {
      display: grid;
      grid-template-columns: 1.1fr 0.9fr;
      gap: 36px;
      align-items: stretch;
    }

    .contact-card {
      background: #FFFDF9;
      border: 1px solid var(--border-subtle);
      border-radius: var(--radius);
      padding: 36px;
      box-shadow: var(--shadow-soft);
    }

    .contact-card h3 {
      font-size: 2.1rem;
      margin-bottom: 10px;
    }

    .contact-card > p {
      color: var(--ink-muted);
      margin-bottom: 26px;
      font-size: 0.95rem;
    }

    .contact-list {
      display: grid;
      gap: 18px;
    }

    .contact-item {
      padding: 16px;
      border-radius: 12px;
      background: var(--bg-cream);
      border: 1px solid var(--border-subtle);
    }

    .contact-label {
      font-size: 0.74rem;
      text-transform: uppercase;
      letter-spacing: 0.14em;
      color: var(--gold);
      font-weight: 700;
      display: block;
      margin-bottom: 2px;
    }

    .contact-value {
      font-size: 1.05rem;
      font-weight: 600;
      color: var(--ink-dark);
    }

    .direct-box {
      background: linear-gradient(155deg, #211913, #140F0B);
      color: var(--ink-light);
      border-radius: var(--radius);
      padding: 36px;
      border: 1px solid var(--border-gold);
      display: flex;
      flex-direction: column;
      justify-content: space-between;
    }

    .direct-box h3 {
      font-size: 2rem;
      color: var(--gold-light);
      margin-bottom: 12px;
    }

    .direct-box p {
      color: rgba(247, 242, 234, 0.82);
      font-size: 0.94rem;
      margin-bottom: 24px;
    }

    .phone-highlight {
      font-family: 'Cormorant Garamond', serif;
      font-size: 2.3rem;
      font-weight: 700;
      color: #FFFDF9;
      letter-spacing: 0.04em;
      margin-bottom: 22px;
    }

    footer {
      background: var(--bg-deep);
      color: rgba(247, 242, 234, 0.75);
      padding: 36px 0;
      border-top: 1px solid var(--border-gold);
      font-size: 0.88rem;
    }

    .footer-inner {
      display: flex;
      flex-wrap: wrap;
      align-items: center;
      justify-content: space-between;
      gap: 16px;
    }

    .modal-backdrop {
      position: fixed;
      inset: 0;
      background: rgba(14, 10, 7, 0.72);
      backdrop-filter: blur(6px);
      display: none;
      align-items: center;
      justify-content: center;
      padding: 20px;
      z-index: 999;
      opacity: 0;
      transition: opacity 0.25s ease;
    }

    .modal-backdrop.active {
      display: flex;
      opacity: 1;
    }

    .modal-card {
      width: min(460px, 100%);
      background: #FFFDF9;
      color: var(--ink-dark);
      border-radius: 20px;
      padding: 32px;
      border: 1px solid var(--border-gold);
      box-shadow: 0 28px 64px rgba(0, 0, 0, 0.35);
      position: relative;
      transform: translateY(14px) scale(0.98);
      transition: transform 0.28s ease;
    }

    .modal-backdrop.active .modal-card {
      transform: translateY(0) scale(1);
    }

    .modal-close {
      position: absolute;
      top: 16px;
      right: 16px;
      width: 36px;
      height: 36px;
      border-radius: 50%;
      border: 1px solid var(--border-subtle);
      background: var(--bg-cream);
      color: var(--ink-dark);
      font-size: 1.2rem;
      cursor: pointer;
      display: grid;
      place-items: center;
    }

    .modal-badge {
      display: inline-block;
      font-size: 0.72rem;
      text-transform: uppercase;
      letter-spacing: 0.16em;
      color: var(--saffron);
      font-weight: 700;
      margin-bottom: 8px;
    }

    .modal-card h3 {
      font-size: 2rem;
      line-height: 1.15;
      margin-bottom: 10px;
    }

    .modal-message {
      background: var(--bg-parchment);
      border-left: 4px solid var(--gold);
      padding: 16px;
      border-radius: 10px;
      font-size: 1rem;
      font-weight: 500;
      color: var(--ink-dark);
      margin: 16px 0 20px;
    }

    .modal-actions {
      display: flex;
      gap: 12px;
      flex-wrap: wrap;
    }

    .modal-actions a,
    .modal-actions button {
      flex: 1;
      text-align: center;
      padding: 12px 16px;
      border-radius: 10px;
      font-weight: 600;
      font-size: 0.9rem;
      cursor: pointer;
    }

    .call-link {
      background: var(--saffron);
      color: #fff;
      border: none;
    }

    .done-btn {
      background: var(--bg-cream);
      color: var(--ink-dark);
      border: 1px solid var(--border-subtle);
    }

    @media (max-width: 960px) {
      .products-grid {
        grid-template-columns: repeat(2, 1fr);
      }
      .contact-grid,
      .purity-grid,
      .quotes-grid {
        grid-template-columns: 1fr;
      }
      nav ul {
        display: none;
      }
    }

    @media (max-width: 600px) {
      .products-grid {
        grid-template-columns: 1fr;
      }
      .hero {
        min-height: 68vh;
        padding: 56px 0;
      }
      .story-highlights {
        grid-template-columns: 1fr;
      }
    }
  </style>
</head>
<body>

  <div class="top-strip">
    <span>Zafraan</span> &bull; 100% Pure &bull; 0% Production &bull; Just From Farm &bull; Direct Order: <span>9419014452</span>
  </div>

  <header>
    <div class="container nav-wrap">
      <a href="#top" class="brand-logo" aria-label="Zafraan Home">
        <svg viewBox="0 0 64 64" fill="none" xmlns="http://www.w3.org/2000/svg">
          <circle cx="32" cy="32" r="29" fill="#17120E" stroke="#C49A45" stroke-width="2"/>
          <circle cx="32" cy="32" r="24.5" stroke="#DFBC6E" stroke-opacity="0.45" stroke-width="1" stroke-dasharray="2 3"/>
          <path d="M32 16C28 23 27 29 32 36C37 29 36 23 32 16Z" fill="#DFBC6E"/>
          <path d="M23 22C21 28 24 34 31 38C29 31 27 26 23 22Z" fill="#C84B28"/>
          <path d="M41 22C43 28 40 34 33 38C35 31 37 26 41 22Z" fill="#C84B28"/>
          <path d="M20 45C25 41 39 41 44 45" stroke="#DFBC6E" stroke-width="1.8" stroke-linecap="round"/>
          <text x="32" y="54" text-anchor="middle" fill="#FFFDF9" font-family="Georgia, serif" font-size="9.5" font-weight="bold" letter-spacing="1.5">ZAFRAAN</text>
        </svg>
        <div>
          <div class="brand-name">ZAFRAAN</div>
          <div class="brand-tag">Kashmiri Farm Harvest</div>
        </div>
      </a>

      <nav>
        <ul>
          <li><a href="#harvest">Harvest</a></li>
          <li><a href="#story">Our Story</a></li>
          <li><a href="#quotes">Purity Quotes</a></li>
          <li><a href="#contact">Contact</a></li>
        </ul>
      </nav>

      <button class="nav-cta" type="button" onclick="openPurchaseModal('Zafraan Kashmiri Harvest')">Purchase</button>
    </div>
  </header>

  <section id="top" class="hero">
    <div class="container hero-content">
      <div class="eyebrow">Kashmir Valley &bull; Just From Farm</div>
      <h1>Pure Earth. 0% Production. <em>Zafraan.</em></h1>
      <p>
        We sell pure things—0% production, just from farm. Kashmiri dry fruits, raw honey, sheelajit, and saffron brought straight from the source.
      </p>
      <div class="hero-actions">
        <a href="#harvest" class="btn-primary">Explore Harvest</a>
        <a href="#contact" class="btn-secondary">Contact Founder</a>
      </div>
    </div>
  </section>

  <div class="purity-strip">
    <div class="container purity-grid">
      <div class="purity-item">
        <div class="purity-badge">100%</div>
        <div>
          <strong>Pure Things</strong>
          <span>Authentic farm-sourced selection</span>
        </div>
      </div>
      <div class="purity-item">
        <div class="purity-badge">0%</div>
        <div>
          <strong>0% Production</strong>
          <span>No factory manufacturing or processing</span>
        </div>
      </div>
      <div class="purity-item">
        <div class="purity-badge">0%</div>
        <div>
          <strong>No Sugar or Pesticides</strong>
          <span>Clean natural harvest with nothing added</span>
        </div>
      </div>
      <div class="purity-item">
        <div class="purity-badge">&#10022;</div>
        <div>
          <strong>Just From Farm</strong>
          <span>Direct from Kashmiri growers</span>
        </div>
      </div>
    </div>
  </div>

  <section id="harvest">
    <div class="container">
      <div class="section-header">
        <div class="eyebrow">Zafraan Price List</div>
        <h2>Pure Farm Selection</h2>
        <p>Every item comes straight from the farm with 0% production.</p>
        <div class="gold-divider"></div>
      </div>

      <div class="products-grid">
        <article class="product-card">
          <div class="product-img-wrap">
            <span class="origin-tag">Kashmir Dry Fruits</span>
            <img src="walnut-giri.jpg" alt="Walnut Giri" />
          </div>
          <div class="product-body">
            <h3 class="product-title">Walnut Giri</h3>
            <p class="product-desc">Kashmiri walnut kernels straight from the farm with 0% production.</p>
            <div class="price-row">
              <span class="price-amount">&#8377;1,700</span>
              <span class="price-unit">per Kg</span>
            </div>
            <button class="purchase-btn" type="button" onclick="openPurchaseModal('Walnut Giri (₹1,700 per Kg)')">Purchase</button>
          </div>
        </article>

        <article class="product-card">
          <div class="product-img-wrap">
            <span class="origin-tag">Kashmir Dry Fruits</span>
            <img src="almonds-giri.jpg" alt="Almonds Giri" />
          </div>
          <div class="product-body">
            <h3 class="product-title">Almonds Giri</h3>
            <p class="product-desc">Pure almond kernels harvested naturally straight from the farm.</p>
            <div class="price-row">
              <span class="price-amount">&#8377;1,400</span>
              <span class="price-unit">per Kg</span>
            </div>
            <button class="purchase-btn" type="button" onclick="openPurchaseModal('Almonds Giri (₹1,400 per Kg)')">Purchase</button>
          </div>
        </article>

        <article class="product-card">
          <div class="product-img-wrap">
            <span class="origin-tag">Mountain Resin</span>
            <img src="sheelajit.jpg" alt="Sheelajit" />
          </div>
          <div class="product-body">
            <h3 class="product-title">Sheelajit</h3>
            <p class="product-desc">Pure mountain sheelajit with 0% production and zero synthetic additives.</p>
            <div class="price-row">
              <span class="price-amount">&#8377;500</span>
              <span class="price-unit">per 10 gram</span>
            </div>
            <button class="purchase-btn" type="button" onclick="openPurchaseModal('Sheelajit (₹500 per 10 gram)')">Purchase</button>
          </div>
        </article>

        <article class="product-card">
          <div class="product-img-wrap">
            <span class="origin-tag">Kashmir Saffron</span>
            <img src="saffron.jpg" alt="Saffron" />
          </div>
          <div class="product-body">
            <h3 class="product-title">Saffron</h3>
            <p class="product-desc">Pure Kashmiri saffron threads brought straight from the farm.</p>
            <div class="price-row">
              <span class="price-amount">&#8377;400</span>
              <span class="price-unit">per gram</span>
            </div>
            <button class="purchase-btn" type="button" onclick="openPurchaseModal('Saffron (₹400 per gram)')">Purchase</button>
          </div>
        </article>

        <article class="product-card">
          <div class="product-img-wrap">
            <span class="origin-tag">100% Pure Honey</span>
            <img src="honey.jpg" alt="Honey" />
          </div>
          <div class="product-body">
            <h3 class="product-title">Honey</h3>
            <p class="product-desc">Honey (100% pure, 0% processing, No sugar pesticides or anything else added) straight from the farm.</p>
            <div class="price-row">
              <span class="price-amount">&#8377;3,000</span>
              <span class="price-unit">per Kg</span>
            </div>
            <button class="purchase-btn" type="button" onclick="openPurchaseModal('Honey (₹3,000 per Kg)')">Purchase</button>
          </div>
        </article>
      </div>
    </div>
  </section>

  <section id="story" class="story-section">
    <div class="container story-grid">
      <div class="story-text">
        <div class="eyebrow">Zafraan Storyline</div>
        <h2>Why Hamdaan Started Zafraan</h2>
        <p>
          <strong>Zafraan</strong> was founded by <strong>Hamdaan</strong> with a clear commitment to honesty in every jar and pack. Instead of relying on factory production, heavy processing, or chemical shortcuts, Zafraan focuses on keeping things pure and straight from the farm.
        </p>
        <div class="story-quote-banner">
          “We sell pure things—0% production, just from farm.”
        </div>
        <p>
          From walnut giri and almonds giri to sheelajit, saffron, and 100% pure honey with zero processing, sugar, or pesticides, every offering reflects nature as it is.
        </p>

        <div class="story-highlights">
          <div class="highlight-box">
            <strong>0% Production</strong>
            <span>No industrial production lines</span>
          </div>
          <div class="highlight-box">
            <strong>Just From Farm</strong>
            <span>Direct farm-to-buyer purity</span>
          </div>
        </div>
      </div>
    </div>
  </section>

  <section id="quotes" class="quotes-section">
    <div class="container">
      <div class="section-header">
        <div class="eyebrow">Purity Quotes</div>
        <h2>We Sell Pure Things — 0% Production, Just From Farm</h2>
        <p>Core words behind Zafraan.</p>
        <div class="gold-divider"></div>
      </div>

      <div class="quotes-grid">
        <div class="quote-card">
          <div class="quote-mark">&ldquo;</div>
          <blockquote>We sell pure things—0% production, just from farm.</blockquote>
          <cite>Zafraan</cite>
        </div>

        <div class="quote-card">
          <div class="quote-mark">&ldquo;</div>
          <blockquote>True value comes from pure things—0% production, just from farm.</blockquote>
          <cite>Zafraan</cite>
        </div>

        <div class="quote-card">
          <div class="quote-mark">&ldquo;</div>
          <blockquote>No factory shortcuts, no added sugar or pesticides—pure things, 0% production, just from farm.</blockquote>
          <cite>Zafraan</cite>
        </div>

        <div class="quote-card">
          <div class="quote-mark">&ldquo;</div>
          <blockquote>Honest harvest from the earth: we sell pure things—0% production, just from farm.</blockquote>
          <cite>Zafraan</cite>
        </div>
      </div>
    </div>
  </section>

  <section id="contact">
    <div class="container">
      <div class="section-header">
        <div class="eyebrow">Contact Details</div>
        <h2>Get in Touch With Zafraan</h2>
        <p>Reach out directly for orders and details.</p>
        <div class="gold-divider"></div>
      </div>

      <div class="contact-grid">
        <div class="contact-card">
          <h3>Contact</h3>
          <p>Direct contact information for Zafraan.</p>

          <div class="contact-list">
            <div class="contact-item">
              <span class="contact-label">Founder</span>
              <div class="contact-value">Hamdaan</div>
            </div>

            <div class="contact-item">
              <span class="contact-label">Email</span>
              <div class="contact-value"><a href="mailto:kaulsameer78@gmail.com">kaulsameer78@gmail.com</a></div>
            </div>

            <div class="contact-item">
              <span class="contact-label">Phone Number</span>
              <div class="contact-value"><a href="tel:9419014452">9419014452</a></div>
            </div>
          </div>
        </div>

        <div class="direct-box">
          <div>
            <div class="eyebrow">Purchase</div>
            <h3>Order Directly</h3>
            <p>
              We sell pure things—0% production, just from farm. Contact directly to place your order.
            </p>
            <div class="phone-highlight">9419014452</div>
          </div>
          <button class="btn-primary" type="button" onclick="openPurchaseModal('Zafraan Order')">Purchase</button>
        </div>
      </div>
    </div>
  </section>

  <footer>
    <div class="container footer-inner">
      <div><strong>ZAFRAAN</strong> &mdash; We sell pure things, 0% production, just from farm.</div>
      <div>Founder: Hamdaan &bull; <a href="mailto:kaulsameer78@gmail.com">kaulsameer78@gmail.com</a> &bull; <a href="tel:9419014452">9419014452</a></div>
    </div>
  </footer>

  <div id="purchaseModal" class="modal-backdrop" role="dialog" aria-modal="true" aria-labelledby="modalTitle">
    <div class="modal-card">
      <button class="modal-close" type="button" aria-label="Close popup" onclick="closePurchaseModal()">&times;</button>
      <div class="modal-badge">Zafraan</div>
      <h3 id="modalTitle">Purchase</h3>
      <p id="modalItemText" style="color: var(--ink-muted); font-size: 0.92rem;"></p>

      <div class="modal-message" id="modalPopupMessage">
        plz contact on 9419014452 to purchase
      </div>

      <div class="modal-actions">
        <a href="tel:9419014452" class="call-link">Call 9419014452</a>
        <button type="button" class="done-btn" onclick="closePurchaseModal()">Close</button>
      </div>
    </div>
  </div>

  <script>
    const modal = document.getElementById('purchaseModal');
    const modalItemText = document.getElementById('modalItemText');
    const modalPopupMessage = document.getElementById('modalPopupMessage');

    function openPurchaseModal(itemName) {
      modalItemText.textContent = itemName ? `Selected: ${itemName}` : '';
      modalPopupMessage.textContent = 'plz contact on 9419014452 to purchase';
      modal.classList.add('active');
    }

    function closePurchaseModal() {
      modal.classList.remove('active');
    }

    modal.addEventListener('click', (event) => {
      if (event.target === modal) {
        closePurchaseModal();
      }
    });

    document.addEventListener('keydown', (event) => {
      if (event.key === 'Escape' && modal.classList.contains('active')) {
        closePurchaseModal();
      }
    });
  </script>
</body>
</html>
