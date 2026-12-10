<!DOCTYPE html>
<html lang="en">
<head>
<meta charset="utf-8">
<meta name="viewport" content="width=device-width, initial-scale=1">
<title>Gibson Ubong Emmanuel | Software, Data and Operations</title>
<meta name="description" content="Portfolio of Gibson Ubong Emmanuel, a technology and operations professional building software for road safety, insurance and Islamic finance.">
<link href="https://fonts.googleapis.com/css2?family=Bricolage+Grotesque:opsz,wght@12..96,600;12..96,800&family=Source+Sans+3:wght@400;600&display=swap" rel="stylesheet">
<style>
:root{--bg:#f3f7f6;--card:#fff;--ink:#132a36;--soft:#4c626d;--line:#d5e1df;--navy:#0d2c40;--teal:#0f7c6c;--amber:#f5b52e;color-scheme:light}
@media(prefers-color-scheme:dark){:root{--bg:#0c1a22;--card:#132733;--ink:#e8f1ef;--soft:#a7bcc3;--line:#274150;--navy:#102f43;--teal:#4cc3ad;color-scheme:dark}}
*{box-sizing:border-box;margin:0;padding:0}
html{scroll-behavior:smooth}
body{background:var(--bg);color:var(--ink);font:18px/1.6 "Source Sans 3",system-ui,sans-serif}
h1,h2,h3{font-family:"Bricolage Grotesque",system-ui,sans-serif;line-height:1.15}
h2{font-size:2rem;margin-bottom:24px}
h3{font-size:1.3rem;margin-bottom:8px}
a{color:inherit}
a:focus-visible{outline:3px solid var(--amber);outline-offset:3px}
.wrap{max-width:1040px;margin:auto;padding:0 24px}
section{padding-top:80px}

header{background:var(--navy);color:#fff}
nav{display:flex;flex-wrap:wrap;justify-content:space-between;gap:12px;padding-top:22px;padding-bottom:22px}
nav a{text-decoration:none;margin-right:18px}
nav a:hover{color:var(--amber)}
.hero{display:grid;grid-template-columns:1.6fr 1fr;gap:48px;align-items:center;padding-top:48px;padding-bottom:64px}
h1{font-size:clamp(2.4rem,6vw,4.2rem);font-weight:800;margin-bottom:20px}
.hero p{font-size:1.2rem;color:#c9dbe2;max-width:34em}
.btns{display:flex;flex-wrap:wrap;gap:12px;margin-top:28px}
.btn{padding:11px 22px;border-radius:8px;border:2px solid var(--amber);text-decoration:none;font-weight:600}
.btn.main{background:var(--amber);color:#14232d}
.photo{width:100%;max-width:300px;aspect-ratio:1;justify-self:center;border-radius:50%;border:8px solid var(--amber);background:#17455f;display:grid;place-items:center;overflow:hidden;position:relative;font:800 4rem "Bricolage Grotesque",sans-serif}
.photo img{position:absolute;inset:0;width:100%;height:100%;object-fit:cover}
.road{height:14px;background:repeating-linear-gradient(90deg,var(--amber) 0 48px,transparent 48px 80px) center/100% 4px no-repeat #132a36}

.two{display:grid;grid-template-columns:1fr 1fr;gap:32px}
.projects{display:grid;grid-template-columns:1fr 1fr;gap:20px}
.card{background:var(--card);border:1px solid var(--line);border-radius:14px;padding:26px}
.card p{color:var(--soft)}
.wide{grid-column:1/-1;background:#0e6458;border:0;color:#fff;display:grid;grid-template-columns:1fr 1fr;gap:28px}
.wide p{color:#d9f0ea}
.wide ul{list-style:none}
.wide li{padding:10px 0;border-bottom:1px solid #ffffff33}
.status{display:inline-block;background:var(--amber);color:#14232d;border-radius:99px;padding:2px 14px;font-size:.9rem;font-weight:600;margin-bottom:14px}
.tags{display:flex;flex-wrap:wrap;gap:8px;list-style:none;margin-top:14px}
.tags li{border:1px solid var(--line);border-radius:6px;padding:2px 12px;font-size:.95rem}

.route{list-style:none;border-left:4px dashed var(--teal);margin-left:8px}
.route li{position:relative;padding:0 0 28px 28px}
.route li::before{content:"";position:absolute;left:-12px;top:7px;width:20px;height:20px;border-radius:50%;background:var(--amber);border:4px solid var(--bg)}
.skills h3{color:var(--teal);font-size:1.1rem}
.skills>div{padding:18px 0;border-top:1px solid var(--line)}
footer{margin-top:90px;background:var(--navy);color:#fff;padding:64px 0 40px}
footer p{color:#c9dbe2;max-width:36em}

@media(max-width:760px){
.hero,.two,.projects,.wide{grid-template-columns:1fr}
.photo{order:-1;max-width:210px}
}
@media(prefers-reduced-motion:reduce){html{scroll-behavior:auto}}
</style>
</head>
<body>
<header>
  <nav class="wrap">
    <strong>Gibson Ubong Emmanuel</strong>
    <div><a href="#work">Work</a><a href="#journey">Journey</a><a href="#skills">Skills</a><a href="#contact">Contact</a></div>
  </nav>
  <div class="wrap hero">
    <div>
      <h1>I build technology that makes operations work.</h1>
      <p>Technology and operations professional with over 5 years of experience across systems, software and business processes. My work spans road safety, motor insurance and Islamic finance.</p>
      <div class="btns">
        <a class="btn main" href="#work">View my work</a>
        <a class="btn" href="mailto:ubonggibs@gmail.com">Email me</a>
      </div>
    </div>
    <div class="photo">GE<img src="assest/head_shot.jpg" alt="Portrait of Gibson Ubong Emmanuel" onerror="this.remove()"></div>
  </div>
</header>
<div class="road"></div>

<main class="wrap">
  <section id="work">
    <h2>Selected work</h2>
    <div class="projects">
      <article class="card wide">
        <div>
          <span class="status">In development</span>
          <h3>Islamic banking fintech app</h3>
          <p>A digital finance app that brings together products designed for Islamic banking customers, helping them save with purpose and meet their obligations.</p>
        </div>
        <ul>
          <li>Halal savings plans for Hajj and Umrah</li>
          <li>Zakat calculator</li>
          <li>More products on the roadmap</li>
        </ul>
      </article>
      <article class="card">
        <h3>Traffic citation system, KASTLEA</h3>
        <p>Helped build the system KASTLEA uses to issue citations to traffic offenders.</p>
      </article>
      <article class="card">
        <h3>Third-party insurance regularisation, FRSC</h3>
        <p>Helped build a system used by the Federal Road Safety Corps to regularise third-party insurance for motorists.</p>
      </article>
      <article class="card" style="grid-column:1/-1">
        <h3>AI-based traffic offender profiling and billing</h3>
        <p>My PGD Data Science capstone: an application for automating offender profiling and billing, built in Python from user interface to database, then tested and refined through iteration.</p>
        <ul class="tags"><li>Python</li><li>SQL</li><li>GitHub</li></ul>
      </article>
    </div>
  </section>

  <section id="journey" class="two">
    <div>
      <h2>My journey</h2>
      <ol class="route">
        <li><h3>System operations and IT support</h3>Maintained critical systems, supported users and improved operational efficiency.</li>
        <li><h3>Software, data and automation</h3>Moved from supporting solutions to building them.</li>
        <li><h3>PGD in Data Science</h3>Completed with a full-stack Python capstone project.</li>
      </ol>
    </div>
    <div>
      <h2>How I work</h2>
      <p>Technology should solve real problems. My operations background helps me see how systems affect people, processes and organisational performance.</p>
      <p style="margin-top:14px">Whether I am developing software, analysing data or improving a workflow, I aim for solutions that are practical and sustainable.</p>
    </div>
  </section>

  <section id="skills" class="skills">
    <h2>Skills and tools</h2>
    <div><h3>Development</h3>Python, SQL, REST APIs, Git and GitHub, JavaScript (learning)</div>
    <div><h3>Data and analytics</h3>Data cleaning, data analysis, Microsoft Excel, Power BI (beginner)</div>
    <div><h3>Operations and delivery</h3>System support, troubleshooting, process improvement, Jira, Trello, Asana, Zendesk</div>
    <div><h3>Currently learning</h3>Advanced Python, software architecture, API integrations, Power BI, cloud technologies, DevOps fundamentals</div>
    <div><h3>Interests</h3>Software engineering, data science, process automation, system integration, digital transformation, AI-assisted development</div>
  </section>
</main>

<footer id="contact">
  <div class="wrap">
    <h2>Let’s build something useful</h2>
    <p>I welcome conversations about software, automation, data and digital transformation.</p>
    <div class="btns">
      <a class="btn main" href="mailto:ubonggibs@gmail.com">ubonggibs@gmail.com</a>
      <a class="btn" href="https://www.linkedin.com/in/ubong-gibson-537830b4">LinkedIn</a>
      <a class="btn" href="https://github.com/unclegibs">GitHub</a>
    </div>
  </div>
</footer>
</body>
</html>

---

> "Technology creates the most value when it bridges the gap between people, processes, and possibilities."
