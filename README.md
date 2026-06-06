index.html
<!DOCTYPE html>
<html lang="en">
<head>
  <meta charset="UTF-8" />
  <meta name="viewport" content="width=device-width, initial-scale=1.0"/>
  <title>Abdul Wasey — Portfolio</title>
  <link href="https://fonts.googleapis.com/css2?family=Cormorant+Garamond:ital,wght@0,300;0,400;0,600;1,300;1,400&family=DM+Mono:wght@300;400;500&display=swap" rel="stylesheet"/>
  <style>
    *, *::before, *::after { box-sizing: border-box; margin: 0; padding: 0; }

    :root {
      --cream: #f5f0e8;
      --ink: #1a1612;
      --rust: #c4622d;
      --muted: #8a7f74;
      --card: #edeae2;
      --border: #d6cfc4;
      --gutter: clamp(1.5rem, 5vw, 4rem);
    }

    html { scroll-behavior: smooth; }

    body {
      font-family: 'DM Mono', monospace;
      background: var(--cream);
      color: var(--ink);
      overflow-x: hidden;
      cursor: none;
    }

    /* ── Custom Cursor ── */
    #cursor {
      position: fixed;
      width: 12px; height: 12px;
      background: var(--rust);
      border-radius: 50%;
      pointer-events: none;
      z-index: 9999;
      transition: transform 0.15s ease, opacity 0.2s;
      transform: translate(-50%, -50%);
    }
    #cursor-ring {
      position: fixed;
      width: 36px; height: 36px;
      border: 1.5px solid var(--rust);
      border-radius: 50%;
      pointer-events: none;
      z-index: 9998;
      transform: translate(-50%, -50%);
      transition: width 0.3s ease, height 0.3s ease, opacity 0.3s, border-color 0.3s;
      opacity: 0.5;
    }
    body:hover #cursor { opacity: 1; }

    /* ── Noise Overlay ── */
    body::before {
      content: '';
      position: fixed; inset: 0;
      background-image: url("data:image/svg+xml,%3Csvg viewBox='0 0 256 256' xmlns='http://www.w3.org/2000/svg'%3E%3Cfilter id='noise'%3E%3CfeTurbulence type='fractalNoise' baseFrequency='0.9' numOctaves='4' stitchTiles='stitch'/%3E%3C/filter%3E%3Crect width='100%25' height='100%25' filter='url(%23noise)' opacity='0.04'/%3E%3C/svg%3E");
      pointer-events: none;
      z-index: 9000;
      opacity: 0.35;
    }

    /* ── Nav ── */
    nav {
      position: fixed; top: 0; left: 0; right: 0;
      z-index: 100;
      display: flex; align-items: center; justify-content: space-between;
      padding: 1.4rem var(--gutter);
      border-bottom: 1px solid transparent;
      transition: border-color 0.3s, background 0.3s;
    }
    nav.scrolled {
      border-color: var(--border);
      background: rgba(245,240,232,0.88);
      backdrop-filter: blur(12px);
    }
    .nav-logo {
      font-family: 'Cormorant Garamond', serif;
      font-size: 1.35rem;
      font-weight: 600;
      letter-spacing: 0.02em;
      color: var(--ink);
      text-decoration: none;
    }
    .nav-links { display: flex; gap: 2.5rem; list-style: none; }
    .nav-links a {
      font-size: 0.72rem;
      letter-spacing: 0.12em;
      text-transform: uppercase;
      color: var(--muted);
      text-decoration: none;
      transition: color 0.2s;
    }
    .nav-links a:hover { color: var(--rust); }

    /* Hamburger */
    .hamburger { display: none; flex-direction: column; gap: 5px; background: none; border: none; cursor: none; padding: 4px; }
    .hamburger span { display: block; width: 22px; height: 1.5px; background: var(--ink); transition: all 0.3s; }
    .hamburger.open span:nth-child(1) { transform: translateY(6.5px) rotate(45deg); }
    .hamburger.open span:nth-child(2) { opacity: 0; }
    .hamburger.open span:nth-child(3) { transform: translateY(-6.5px) rotate(-45deg); }

    .mobile-menu {
      display: none; position: fixed; inset: 0; background: var(--cream);
      z-index: 90; flex-direction: column; align-items: center; justify-content: center;
      gap: 2.5rem;
    }
    .mobile-menu.open { display: flex; }
    .mobile-menu a {
      font-family: 'Cormorant Garamond', serif;
      font-size: 2.5rem; font-weight: 300;
      color: var(--ink); text-decoration: none;
      transition: color 0.2s;
    }
    .mobile-menu a:hover { color: var(--rust); }

    /* ── Hero ── */
    #hero {
      min-height: 100svh;
      display: grid;
      grid-template-columns: 1fr 1fr;
      align-items: center;
      padding: 8rem var(--gutter) 4rem;
      gap: 4rem;
      position: relative;
      overflow: hidden;
    }

    .hero-bg-text {
      position: absolute;
      bottom: -2rem; right: -1rem;
      font-family: 'Cormorant Garamond', serif;
      font-size: clamp(8rem, 18vw, 22rem);
      font-weight: 300;
      color: transparent;
      -webkit-text-stroke: 1px var(--border);
      line-height: 1;
      pointer-events: none;
      user-select: none;
    }

    .hero-label {
      font-size: 0.68rem;
      letter-spacing: 0.18em;
      text-transform: uppercase;
      color: var(--rust);
      margin-bottom: 1.2rem;
    }
    .hero-name {
      font-family: 'Cormorant Garamond', serif;
      font-size: clamp(3.5rem, 7vw, 6.5rem);
      font-weight: 300;
      line-height: 1.05;
      letter-spacing: -0.01em;
      margin-bottom: 1.5rem;
    }
    .hero-name em { font-style: italic; color: var(--rust); }
    .hero-desc {
      font-size: 0.78rem;
      line-height: 1.9;
      color: var(--muted);
      max-width: 38ch;
      margin-bottom: 2.5rem;
    }
    .hero-cta {
      display: inline-flex; align-items: center; gap: 0.8rem;
      font-size: 0.72rem; letter-spacing: 0.1em; text-transform: uppercase;
      color: var(--ink); text-decoration: none;
      border-bottom: 1px solid var(--ink);
      padding-bottom: 3px;
      transition: color 0.2s, border-color 0.2s;
    }
    .hero-cta:hover { color: var(--rust); border-color: var(--rust); }
    .hero-cta svg { transition: transform 0.2s; }
    .hero-cta:hover svg { transform: translateX(4px); }

    .hero-image-wrap {
      position: relative;
      display: flex; align-items: center; justify-content: center;
    }
    .hero-avatar-placeholder {
      width: clamp(220px, 35vw, 380px);
      aspect-ratio: 3/4;
      background: linear-gradient(135deg, #d6cfc4 0%, #c4bdb4 100%);
      border-radius: 2px;
      display: flex; flex-direction: column;
      align-items: center; justify-content: center;
      gap: 0.5rem;
      position: relative; z-index: 1;
    }
    .hero-avatar-placeholder svg { opacity: 0.35; }
    .hero-avatar-placeholder span {
      font-size: 0.68rem; letter-spacing: 0.1em;
      text-transform: uppercase; color: var(--muted);
    }
    /* Initials avatar */
    .hero-initials {
      width: clamp(220px, 35vw, 380px);
      aspect-ratio: 3/4;
      background: linear-gradient(145deg, #2a2218 0%, #3d3025 100%);
      border-radius: 2px;
      display: flex; flex-direction: column;
      align-items: center; justify-content: center;
      position: relative; z-index: 1;
    }
    .hero-initials-text {
      font-family: 'Cormorant Garamond', serif;
      font-size: clamp(4rem, 10vw, 7rem);
      font-weight: 300;
      color: var(--cream);
      letter-spacing: 0.05em;
      line-height: 1;
    }
    .hero-initials-text em { color: var(--rust); font-style: normal; }
    .hero-initials-sub {
      font-size: 0.62rem; letter-spacing: 0.2em;
      text-transform: uppercase; color: var(--muted);
      margin-top: 0.8rem;
    }
    .hero-frame {
      position: absolute;
      width: clamp(220px, 35vw, 380px);
      aspect-ratio: 3/4;
      border: 1px solid var(--rust);
      border-radius: 2px;
      transform: translate(14px, 14px);
    }

    /* ── Section Shell ── */
    section { padding: 6rem var(--gutter); }
    .section-header {
      display: flex; align-items: baseline; gap: 1.5rem;
      margin-bottom: 3.5rem;
    }
    .section-num {
      font-size: 0.65rem; letter-spacing: 0.15em;
      text-transform: uppercase; color: var(--rust);
    }
    .section-title {
      font-family: 'Cormorant Garamond', serif;
      font-size: clamp(2rem, 4vw, 3.2rem);
      font-weight: 300;
    }
    .section-line {
      flex: 1; height: 1px; background: var(--border);
    }

    /* ── About ── */
    #about { background: var(--card); }
    .about-grid {
      display: grid;
      grid-template-columns: 1fr 1fr;
      gap: 4rem;
      align-items: start;
    }
    .about-text p {
      font-size: 0.8rem; line-height: 2;
      color: var(--muted); margin-bottom: 1.2rem;
    }
    .about-text p:last-child { margin-bottom: 0; }
    .about-stats {
      display: flex; flex-direction: column; gap: 2rem;
    }
    .stat { border-top: 1px solid var(--border); padding-top: 1.2rem; }
    .stat-num {
      font-family: 'Cormorant Garamond', serif;
      font-size: 3.5rem; font-weight: 300; line-height: 1;
      color: var(--ink);
    }
    .stat-num span { color: var(--rust); }
    .stat-label {
      font-size: 0.68rem; letter-spacing: 0.12em;
      text-transform: uppercase; color: var(--muted);
      margin-top: 0.3rem;
    }

    /* ── Skills ── */
    #skills { background: var(--cream); }
    .skills-categories {
      display: grid;
      grid-template-columns: repeat(auto-fill, minmax(min(100%, 260px), 1fr));
      gap: 1.5rem;
    }
    .skill-category {
      background: var(--card);
      border: 1px solid var(--border);
      border-radius: 2px;
      padding: 1.8rem;
      transition: transform 0.25s, box-shadow 0.25s;
    }
    .skill-category:hover {
      transform: translateY(-4px);
      box-shadow: 0 12px 30px rgba(26,22,18,0.08);
    }
    .skill-cat-icon {
      font-size: 1.6rem; margin-bottom: 1rem;
    }
    .skill-cat-title {
      font-family: 'Cormorant Garamond', serif;
      font-size: 1.25rem; font-weight: 400;
      margin-bottom: 1rem; color: var(--ink);
    }
    .skill-tags { display: flex; flex-wrap: wrap; gap: 0.5rem; }
    .skill-tag {
      font-size: 0.62rem; letter-spacing: 0.08em;
      text-transform: uppercase;
      padding: 0.3rem 0.7rem;
      border: 1px solid var(--border);
      border-radius: 1px;
      color: var(--muted);
      transition: border-color 0.2s, color 0.2s;
    }
    .skill-category:hover .skill-tag {
      border-color: var(--rust);
      color: var(--ink);
    }

    /* ── Projects ── */
    #projects { background: var(--card); }
    #projects .projects-grid {
      display: grid;
      grid-template-columns: repeat(auto-fill, minmax(min(100%, 340px), 1fr));
      gap: 1.5rem;
    }
    .project-card {
      background: var(--cream);
      border: 1px solid var(--border);
      border-radius: 2px;
      overflow: hidden;
      transition: transform 0.3s ease, box-shadow 0.3s ease;
      position: relative;
    }
    .project-card:hover {
      transform: translateY(-6px);
      box-shadow: 0 20px 40px rgba(26,22,18,0.1);
    }
    .project-thumb {
      height: 200px;
      display: flex; align-items: center; justify-content: center;
      font-family: 'Cormorant Garamond', serif;
      font-size: 4rem; color: rgba(255,255,255,0.25);
      position: relative; overflow: hidden;
    }
    .project-thumb::after {
      content: '';
      position: absolute; inset: 0;
      background: linear-gradient(to bottom, transparent 50%, rgba(0,0,0,0.08));
    }
    .project-body { padding: 1.5rem; }
    .project-tag {
      font-size: 0.62rem; letter-spacing: 0.14em;
      text-transform: uppercase; color: var(--rust);
      margin-bottom: 0.6rem;
    }
    .project-title {
      font-family: 'Cormorant Garamond', serif;
      font-size: 1.5rem; font-weight: 400;
      margin-bottom: 0.7rem; line-height: 1.2;
    }
    .project-desc {
      font-size: 0.73rem; line-height: 1.85;
      color: var(--muted); margin-bottom: 1.2rem;
    }
    .project-links { display: flex; gap: 1.2rem; }
    .project-link {
      font-size: 0.68rem; letter-spacing: 0.1em;
      text-transform: uppercase; color: var(--ink);
      text-decoration: none; border-bottom: 1px solid var(--border);
      padding-bottom: 2px; transition: color 0.2s, border-color 0.2s;
    }
    .project-link:hover { color: var(--rust); border-color: var(--rust); }

    /* ── Contact ── */
    #contact { text-align: center; background: var(--cream); }
    .contact-inner { max-width: 540px; margin: 0 auto; }
    .contact-lead {
      font-family: 'Cormorant Garamond', serif;
      font-size: clamp(2rem, 4vw, 3rem);
      font-weight: 300; line-height: 1.2;
      margin-bottom: 1.2rem;
    }
    .contact-lead em { font-style: italic; color: var(--rust); }
    .contact-sub {
      font-size: 0.75rem; line-height: 1.9;
      color: var(--muted); margin-bottom: 2.5rem;
    }
    .contact-email {
      display: inline-block;
      font-family: 'Cormorant Garamond', serif;
      font-size: 1.6rem; font-weight: 300;
      color: var(--ink); text-decoration: none;
      border-bottom: 1px solid var(--ink);
      padding-bottom: 4px;
      transition: color 0.2s, border-color 0.2s;
      margin-bottom: 2.5rem;
    }
    .contact-email:hover { color: var(--rust); border-color: var(--rust); }
    .social-links { display: flex; justify-content: center; gap: 1.8rem; flex-wrap: wrap; }
    .social-link {
      font-size: 0.68rem; letter-spacing: 0.12em;
      text-transform: uppercase; color: var(--muted);
      text-decoration: none; transition: color 0.2s;
    }
    .social-link:hover { color: var(--rust); }

    /* ── Footer ── */
    footer {
      border-top: 1px solid var(--border);
      padding: 1.5rem var(--gutter);
      display: flex; align-items: center; justify-content: space-between;
    }
    .footer-copy {
      font-size: 0.65rem; letter-spacing: 0.08em;
      color: var(--muted);
    }
    .footer-back {
      font-size: 0.65rem; letter-spacing: 0.1em;
      text-transform: uppercase; color: var(--muted);
      text-decoration: none; transition: color 0.2s;
    }
    .footer-back:hover { color: var(--rust); }

    /* ── Animations ── */
    .reveal {
      opacity: 0; transform: translateY(28px);
      transition: opacity 0.7s ease, transform 0.7s ease;
    }
    .reveal.visible { opacity: 1; transform: none; }
    .reveal-delay-1 { transition-delay: 0.1s; }
    .reveal-delay-2 { transition-delay: 0.2s; }
    .reveal-delay-3 { transition-delay: 0.3s; }

    /* ── Responsive ── */
    @media (max-width: 768px) {
      #hero {
        grid-template-columns: 1fr;
        text-align: center;
        padding-top: 7rem;
      }
      .hero-desc { margin: 0 auto 2.5rem; }
      .hero-cta { margin: 0 auto; }
      .hero-image-wrap { order: -1; }
      .hero-bg-text { font-size: 30vw; }
      .about-grid { grid-template-columns: 1fr; gap: 2.5rem; }
      .nav-links { display: none; }
      .hamburger { display: flex; }
    }
    @media (max-width: 480px) {
      .section-line { display: none; }
    }
  </style>
</head>
<body>

<!-- Custom Cursor -->
<div id="cursor"></div>
<div id="cursor-ring"></div>

<!-- Nav -->
<nav id="navbar">
  <a href="#hero" class="nav-logo">Abdul Wasey</a>
  <ul class="nav-links">
    <li><a href="#about">About</a></li>
    <li><a href="#skills">Skills</a></li>
    <li><a href="#projects">Projects</a></li>
    <li><a href="#contact">Contact</a></li>
  </ul>
  <button class="hamburger" id="hamburger" aria-label="Menu">
    <span></span><span></span><span></span>
  </button>
</nav>

<!-- Mobile Menu -->
<div class="mobile-menu" id="mobile-menu">
  <a href="#about" class="mobile-nav-link">About</a>
  <a href="#skills" class="mobile-nav-link">Skills</a>
  <a href="#projects" class="mobile-nav-link">Projects</a>
  <a href="#contact" class="mobile-nav-link">Contact</a>
</div>

<!-- Hero -->
<section id="hero">
  <div class="hero-content">
    <p class="hero-label reveal">Developer &amp; Problem Solver · 2026</p>
    <h1 class="hero-name reveal reveal-delay-1">
      Abdul<br><em>Wasey</em>
    </h1>
    <p class="hero-desc reveal reveal-delay-2">
      A passionate developer who loves crafting clean, efficient, and
      user-friendly digital experiences. I turn complex problems into
      elegant solutions — one line of code at a time.
    </p>
    <a href="#projects" class="hero-cta reveal reveal-delay-3">
      View My Work
      <svg width="16" height="16" fill="none" stroke="currentColor" stroke-width="1.5" viewBox="0 0 24 24">
        <path d="M5 12h14M13 6l6 6-6 6"/>
      </svg>
    </a>
  </div>
  <div class="hero-image-wrap reveal reveal-delay-2">
    <div class="hero-initials">
      <div class="hero-initials-text">A<em>W</em></div>
      <div class="hero-initials-sub">Abdul Wasey</div>
    </div>
    <div class="hero-frame"></div>
  </div>
  <div class="hero-bg-text" aria-hidden="true">AW</div>
</section>

<!-- About -->
<section id="about">
  <div class="section-header">
    <span class="section-num">01</span>
    <h2 class="section-title">About Me</h2>
    <div class="section-line"></div>
  </div>
  <div class="about-grid">
    <div class="about-text reveal">
      <p>
        Hi, I'm Abdul Wasey — a developer with a genuine passion for building
        things that matter. I enjoy working across the stack, from crafting
        pixel-perfect interfaces to architecting reliable back-end systems.
      </p>
      <p>
        I believe in writing code that is not just functional, but readable,
        maintainable, and purposeful. Every project is an opportunity to learn
        something new and deliver something meaningful.
      </p>
      <p>
        When I'm not coding, you'll find me exploring new technologies, contributing
        to open-source projects, or sharpening my problem-solving skills through
        competitive programming challenges.
      </p>
    </div>
    <div class="about-stats reveal reveal-delay-1">
      <div class="stat">
        <div class="stat-num">3<span>+</span></div>
        <div class="stat-label">Years of Experience</div>
      </div>
      <div class="stat">
        <div class="stat-num">20<span>+</span></div>
        <div class="stat-label">Projects Completed</div>
      </div>
      <div class="stat">
        <div class="stat-num">10<span>+</span></div>
        <div class="stat-label">Happy Clients</div>
      </div>
    </div>
  </div>
</section>

<!-- Skills -->
<section id="skills">
  <div class="section-header">
    <span class="section-num">02</span>
    <h2 class="section-title">Skills</h2>
    <div class="section-line"></div>
  </div>
  <div class="skills-categories">

    <div class="skill-category reveal">
      <div class="skill-cat-icon">🖥️</div>
      <h3 class="skill-cat-title">Front-End</h3>
      <div class="skill-tags">
        <span class="skill-tag">HTML5</span>
        <span class="skill-tag">CSS3</span>
        <span class="skill-tag">JavaScript</span>
        <span class="skill-tag">React</span>
        <span class="skill-tag">Responsive Design</span>
      </div>
    </div>

    <div class="skill-category reveal reveal-delay-1">
      <div class="skill-cat-icon">⚙️</div>
      <h3 class="skill-cat-title">Back-End</h3>
      <div class="skill-tags">
        <span class="skill-tag">Node.js</span>
        <span class="skill-tag">Python</span>
        <span class="skill-tag">REST APIs</span>
        <span class="skill-tag">Express</span>
        <span class="skill-tag">Flask</span>
      </div>
    </div>

    <div class="skill-category reveal reveal-delay-2">
      <div class="skill-cat-icon">🗄️</div>
      <h3 class="skill-cat-title">Databases</h3>
      <div class="skill-tags">
        <span class="skill-tag">MySQL</span>
        <span class="skill-tag">MongoDB</span>
        <span class="skill-tag">PostgreSQL</span>
        <span class="skill-tag">Firebase</span>
      </div>
    </div>

    <div class="skill-category reveal">
      <div class="skill-cat-icon">🛠️</div>
      <h3 class="skill-cat-title">Tools & Workflow</h3>
      <div class="skill-tags">
        <span class="skill-tag">Git & GitHub</span>
        <span class="skill-tag">VS Code</span>
        <span class="skill-tag">Linux</span>
        <span class="skill-tag">Docker</span>
        <span class="skill-tag">Figma</span>
      </div>
    </div>

    <div class="skill-category reveal reveal-delay-1">
      <div class="skill-cat-icon">🧠</div>
      <h3 class="skill-cat-title">CS Fundamentals</h3>
      <div class="skill-tags">
        <span class="skill-tag">Data Structures</span>
        <span class="skill-tag">Algorithms</span>
        <span class="skill-tag">OOP</span>
        <span class="skill-tag">Problem Solving</span>
      </div>
    </div>

    <div class="skill-category reveal reveal-delay-2">
      <div class="skill-cat-icon">🌐</div>
      <h3 class="skill-cat-title">Other</h3>
      <div class="skill-tags">
        <span class="skill-tag">TypeScript</span>
        <span class="skill-tag">C++</span>
        <span class="skill-tag">Accessibility</span>
        <span class="skill-tag">SEO Basics</span>
      </div>
    </div>

  </div>
</section>

<!-- Projects -->
<section id="projects">
  <div class="section-header">
    <span class="section-num">03</span>
    <h2 class="section-title">Projects</h2>
    <div class="section-line"></div>
  </div>
  <div class="projects-grid">

    <article class="project-card reveal">
      <div class="project-thumb" style="background:linear-gradient(135deg,#2a3a2a,#3d5a3d);">◈</div>
      <div class="project-body">
        <p class="project-tag">Full-Stack · Web App</p>
        <h3 class="project-title">Task Management App</h3>
        <p class="project-desc">A productivity app with real-time task tracking, drag-and-drop boards, user authentication, and team collaboration features. Built with React and Node.js.</p>
        <div class="project-links">
          <a href="#" class="project-link">Live Demo ↗</a>
          <a href="#" class="project-link">GitHub</a>
        </div>
      </div>
    </article>

    <article class="project-card reveal reveal-delay-1">
      <div class="project-thumb" style="background:linear-gradient(135deg,#2a2a3a,#3d3d5a);">⬡</div>
      <div class="project-body">
        <p class="project-tag">Python · Data</p>
        <h3 class="project-title">Weather Dashboard</h3>
        <p class="project-desc">A responsive weather dashboard consuming a public REST API, displaying forecasts with interactive charts, location search, and unit conversion.</p>
        <div class="project-links">
          <a href="#" class="project-link">Live Demo ↗</a>
          <a href="#" class="project-link">GitHub</a>
        </div>
      </div>
    </article>

    <article class="project-card reveal reveal-delay-2">
      <div class="project-thumb" style="background:linear-gradient(135deg,#3a2a2a,#5a3d3d);">◉</div>
      <div class="project-body">
        <p class="project-tag">E-Commerce · Full-Stack</p>
        <h3 class="project-title">Online Store</h3>
        <p class="project-desc">A fully functional e-commerce platform with product listings, shopping cart, secure checkout flow, and an admin panel for inventory management.</p>
        <div class="project-links">
          <a href="#" class="project-link">Live Demo ↗</a>
          <a href="#" class="project-link">GitHub</a>
        </div>
      </div>
    </article>

    <article class="project-card reveal">
      <div class="project-thumb" style="background:linear-gradient(135deg,#2a3a38,#3d5a56);">◇</div>
      <div class="project-body">
        <p class="project-tag">CLI Tool · Python</p>
        <h3 class="project-title">Expense Tracker CLI</h3>
        <p class="project-desc">A command-line expense tracker with category tagging, monthly summaries, CSV export, and colourful terminal output using Python and SQLite.</p>
        <div class="project-links">
          <a href="#" class="project-link">GitHub ↗</a>
        </div>
      </div>
    </article>

    <article class="project-card reveal reveal-delay-1">
      <div class="project-thumb" style="background:linear-gradient(135deg,#38342a,#5a503d);">▲</div>
      <div class="project-body">
        <p class="project-tag">Portfolio · Design</p>
        <h3 class="project-title">This Portfolio</h3>
        <p class="project-desc">A hand-crafted personal portfolio in a single HTML file — no frameworks, no dependencies — just clean HTML, CSS, and vanilla JavaScript.</p>
        <div class="project-links">
          <a href="#" class="project-link">View Source</a>
        </div>
      </div>
    </article>

    <article class="project-card reveal reveal-delay-2">
      <div class="project-thumb" style="background:linear-gradient(135deg,#382a38,#5a3d5a);">✦</div>
      <div class="project-body">
        <p class="project-tag">Algorithm · C++</p>
        <h3 class="project-title">Sorting Visualizer</h3>
        <p class="project-desc">An interactive web-based visualizer for classic sorting algorithms — bubble, merge, quick, and heap sort — with adjustable speed and array size.</p>
        <div class="project-links">
          <a href="#" class="project-link">Live Demo ↗</a>
          <a href="#" class="project-link">GitHub</a>
        </div>
      </div>
    </article>

  </div>
</section>

<!-- Contact -->
<section id="contact">
  <div class="contact-inner">
    <h2 class="contact-lead reveal">Let's build something <em>great</em> together.</h2>
    <p class="contact-sub reveal reveal-delay-1">
      I'm open to new opportunities, freelance projects, and collaborations.
      Whether you have a question or just want to say hi — my inbox is always open.
    </p>
    <a href="mailto:abdulwasey@email.com" class="contact-email reveal reveal-delay-2">
      abdulwasey@email.com
    </a>
    <div class="social-links reveal reveal-delay-3">
      <a href="#" class="social-link">GitHub</a>
      <a href="#" class="social-link">LinkedIn</a>
      <a href="#" class="social-link">Twitter/X</a>
    </div>
  </div>
</section>

<!-- Footer -->
<footer>
  <p class="footer-copy">© 2026 Abdul Wasey. Designed &amp; built with care.</p>
  <a href="#hero" class="footer-back">Back to top ↑</a>
</footer>

<script>
  // ── Custom Cursor ──
  const cursor = document.getElementById('cursor');
  const ring   = document.getElementById('cursor-ring');
  let rx = 0, ry = 0, cx = 0, cy = 0;

  document.addEventListener('mousemove', e => {
    cx = e.clientX; cy = e.clientY;
    cursor.style.left = cx + 'px';
    cursor.style.top  = cy + 'px';
  });

  (function animRing() {
    rx += (cx - rx) * 0.12;
    ry += (cy - ry) * 0.12;
    ring.style.left = rx + 'px';
    ring.style.top  = ry + 'px';
    requestAnimationFrame(animRing);
  })();

  document.querySelectorAll('a, button').forEach(el => {
    el.addEventListener('mouseenter', () => {
      cursor.style.transform = 'translate(-50%,-50%) scale(2)';
      ring.style.width  = '52px';
      ring.style.height = '52px';
      ring.style.opacity = '0.25';
    });
    el.addEventListener('mouseleave', () => {
      cursor.style.transform = 'translate(-50%,-50%) scale(1)';
      ring.style.width  = '36px';
      ring.style.height = '36px';
      ring.style.opacity = '0.5';
    });
  });

  // ── Navbar scroll ──
  const navbar = document.getElementById('navbar');
  window.addEventListener('scroll', () => {
    navbar.classList.toggle('scrolled', window.scrollY > 40);
  });

  // ── Hamburger ──
  const hamburger  = document.getElementById('hamburger');
  const mobileMenu = document.getElementById('mobile-menu');
  hamburger.addEventListener('click', () => {
    hamburger.classList.toggle('open');
    mobileMenu.classList.toggle('open');
    document.body.style.overflow = mobileMenu.classList.contains('open') ? 'hidden' : '';
  });
  document.querySelectorAll('.mobile-nav-link').forEach(link => {
    link.addEventListener('click', () => {
      hamburger.classList.remove('open');
      mobileMenu.classList.remove('open');
      document.body.style.overflow = '';
    });
  });

  // ── Scroll reveal ──
  const revealEls = document.querySelectorAll('.reveal');
  const observer  = new IntersectionObserver(entries => {
    entries.forEach(e => {
      if (e.isIntersecting) { e.target.classList.add('visible'); observer.unobserve(e.target); }
    });
  }, { threshold: 0.12 });
  revealEls.forEach(el => observer.observe(el));

  // ── Hero reveals on load ──
  window.addEventListener('load', () => {
    document.querySelectorAll('#hero .reveal').forEach((el, i) => {
      setTimeout(() => el.classList.add('visible'), 200 + i * 130);
    });
  });

  // ── Active nav link highlight ──
  const sections = document.querySelectorAll('section[id]');
  const navLinks = document.querySelectorAll('.nav-links a');
  const activeSpy = new IntersectionObserver(entries => {
    entries.forEach(e => {
      if (e.isIntersecting) {
        navLinks.forEach(a => a.style.color = '');
        const link = document.querySelector(`.nav-links a[href="#${e.target.id}"]`);
        if (link) link.style.color = 'var(--rust)';
      }
    });
  }, { threshold: 0.4 });
  sections.forEach(s => activeSpy.observe(s));
</script>
</body>
</html>
