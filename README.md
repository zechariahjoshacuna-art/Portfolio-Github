<!DOCTYPE html>
<html lang="en">
<head>
<meta charset="UTF-8">
<meta name="viewport" content="width=device-width, initial-scale=1.0">
<title>Zechariah Josh Acuna | Portfolio</title>

<link href="https://fonts.googleapis.com/css2?family=Inter:wght@400;500;600;700;800&family=Montserrat:wght@500;600;700;800&family=Playfair+Display:wght@600;700&display=swap" rel="stylesheet">

<style>
:root{
--background:#080d19;
--surface:#111a2b;
--surface-light:#18243a;
--text:#e5e7eb;
--muted:#94a3b8;
--blue:#60a5fa;
--purple:#c084fc;
--green:#4ade80;
--orange:#fb923c;
--pink:#f472b6;
--cyan:#22d3ee;
--gold:#facc15;
--border:rgba(148,163,184,.16);
}

*{
margin:0;
padding:0;
box-sizing:border-box;
scroll-behavior:smooth;
}

body{
font-family:'Inter',sans-serif;
background:var(--background);
color:var(--text);
line-height:1.7;
overflow-x:hidden;
background-image:
radial-gradient(circle at 15% 15%,rgba(96,165,250,.08),transparent 25%),
radial-gradient(circle at 85% 55%,rgba(192,132,252,.07),transparent 28%);
}

a{
color:inherit;
text-decoration:none;
}

.container{
width:min(1100px,90%);
margin:auto;
}

/* NAVIGATION */

header{
position:fixed;
top:0;
left:0;
width:100%;
z-index:1000;
background:rgba(8,13,25,.92);
backdrop-filter:blur(15px);
border-bottom:1px solid var(--border);
box-shadow:0 10px 35px rgba(0,0,0,.18);
}

nav{
min-height:75px;
display:flex;
justify-content:space-between;
align-items:center;
gap:25px;
}

.logo{
font-family:'Montserrat',sans-serif;
font-size:1.5rem;
font-weight:800;
color:var(--blue);
letter-spacing:2px;
}

.nav-links{
display:flex;
align-items:center;
flex-wrap:wrap;
gap:12px;
list-style:none;
}

.nav-links a{
display:inline-block;
padding:8px 10px;
border-radius:8px;
color:var(--muted);
font-size:.82rem;
transition:.3s;
}

.nav-links a:hover,
.nav-links a.active{
color:var(--text);
background:rgba(96,165,250,.12);
}

/* SECTIONS */

section{
padding:100px 0;
scroll-margin-top:70px;
}

.section-label{
display:inline-flex;
align-items:center;
gap:10px;
padding:7px 13px;
border:1px solid rgba(96,165,250,.25);
border-radius:999px;
background:linear-gradient(90deg,rgba(96,165,250,.10),rgba(192,132,252,.08));
color:var(--blue);
font-size:.8rem;
font-weight:700;
letter-spacing:3px;
margin-bottom:12px;
}

.section-label::before{
content:"";
width:8px;
height:8px;
border-radius:50%;
background:var(--cyan);
box-shadow:0 0 12px var(--cyan);
}

.section-title{
font-family:'Montserrat',sans-serif;
font-size:clamp(2rem,4vw,2.8rem);
font-weight:800;
letter-spacing:-.5px;
margin-bottom:20px;
}

.section-title::after{
content:"";
display:block;
width:58px;
height:4px;
margin-top:12px;
border-radius:5px;
background:linear-gradient(90deg,var(--blue),var(--purple));
}

.section-description{
color:var(--muted);
max-width:650px;
margin-bottom:40px;
border-left:2px solid rgba(96,165,250,.35);
padding-left:16px;
}

/* HOME */

#home{
min-height:100vh;
display:flex;
align-items:center;
padding-top:130px;
background:
radial-gradient(circle at 80% 20%,rgba(96,165,250,.12),transparent 30%),
radial-gradient(circle at 10% 80%,rgba(192,132,252,.09),transparent 30%);
position:relative;
isolation:isolate;
overflow:hidden;
}

#home::after{
content:"";
position:absolute;
width:420px;
height:420px;
right:-120px;
bottom:-120px;
border-radius:50%;
border:1px solid rgba(96,165,250,.18);
box-shadow:
0 0 0 35px rgba(96,165,250,.025),
0 0 0 75px rgba(192,132,252,.025);
z-index:-1;
}

.home-content{
max-width:850px;
animation:fadeUp .9s ease both;
}

.home-tag{
display:inline-block;
padding:8px 16px;
border:1px solid rgba(96,165,250,.3);
border-radius:30px;
color:var(--blue);
font-size:.85rem;
margin-bottom:25px;
background:rgba(96,165,250,.07);
box-shadow:0 0 25px rgba(96,165,250,.08);
}

.home-content h1{
font-family:'Montserrat',sans-serif;
font-size:clamp(2.8rem,7vw,5rem);
line-height:1.15;
margin-bottom:20px;
}

.highlight{
background:linear-gradient(90deg,#60a5fa,#c084fc,#22d3ee);
background-size:200% auto;
-webkit-background-clip:text;
background-clip:text;
-webkit-text-fill-color:transparent;
animation:gradientMove 5s linear infinite;
}

.home-content p{
color:var(--muted);
font-size:1.1rem;
max-width:650px;
margin-bottom:30px;
}

.button{
display:inline-block;
padding:13px 25px;
background:var(--blue);
color:#08111f;
font-weight:700;
border-radius:8px;
transition:.3s;
box-shadow:0 8px 25px rgba(96,165,250,.2);
}

.button:hover{
background:#93c5fd;
transform:translateY(-3px);
}

.button-outline{
display:inline-block;
padding:12px 25px;
border:1px solid var(--border);
color:var(--text);
font-weight:600;
border-radius:8px;
margin-left:10px;
transition:.3s;
background:rgba(255,255,255,.02);
}

.button-outline:hover{
border-color:var(--blue);
color:var(--blue);
}

/* ABOUT */

#about,
#skills,
#projects,
#goals,
#contact{
background:#0b1220;
}

.about-content{
display:flex;
align-items:center;
gap:55px;
}

.about-image{
flex:0 0 340px;
position:relative;
}

.about-image::before{
content:"";
position:absolute;
inset:-10px 10px 10px -10px;
border:2px solid rgba(96,165,250,.45);
border-radius:20px;
z-index:-1;
}

.about-image img{
width:100%;
height:430px;
object-fit:cover;
object-position:center;
border-radius:18px;
border:1px solid var(--border);
box-shadow:0 20px 50px rgba(0,0,0,.3);
transition:transform .5s,filter .5s;
}

.about-image:hover img{
transform:translate(-4px,-4px);
filter:saturate(1.15);
}

.about-text{
flex:1;
}

.about-text p{
color:var(--muted);
margin-bottom:18px;
}

.about-details{
display:grid;
grid-template-columns:repeat(2,1fr);
gap:15px;
margin-top:25px;
}

.detail-item{
padding:15px;
background:linear-gradient(145deg,rgba(17,26,43,.96),rgba(24,36,58,.78));
border-radius:10px;
border:1px solid var(--border);
box-shadow:0 12px 35px rgba(0,0,0,.12);
}

.detail-item strong{
display:block;
color:var(--blue);
font-size:.8rem;
margin-bottom:5px;
}

.detail-item span{
font-size:.9rem;
}

/* EDUCATION */

.timeline{
border-left:2px solid rgba(96,165,250,.4);
padding-left:30px;
margin-left:10px;
}

.timeline-item{
position:relative;
background:linear-gradient(145deg,rgba(17,26,43,.96),rgba(24,36,58,.78));
padding:25px;
margin-bottom:25px;
border-radius:12px;
border:1px solid var(--border);
border-left:3px solid var(--blue);
transition:transform .3s,border-color .3s;
box-shadow:0 12px 35px rgba(0,0,0,.12);
}

.timeline-item:hover{
transform:translateX(6px);
border-color:rgba(96,165,250,.5);
}

.timeline-item::before{
content:'';
position:absolute;
left:-39px;
top:30px;
width:14px;
height:14px;
border-radius:50%;
background:var(--blue);
border:4px solid var(--background);
}

.timeline-item h3{
font-family:'Montserrat',sans-serif;
margin-bottom:8px;
}

.timeline-item .school{
display:inline-block;
padding:5px 10px;
border-radius:6px;
background:rgba(96,165,250,.09);
color:var(--blue);
font-weight:600;
}

.timeline-item p{
color:var(--muted);
font-size:.92rem;
line-height:1.8;
}

.timeline-date{
display:inline-block;
color:var(--gold);
font-size:.82rem;
margin-top:10px;
padding:6px 12px;
border-radius:999px;
background:rgba(250,204,21,.08);
border:1px solid rgba(250,204,21,.18);
}

/* CARDS */

.card-container{
display:grid;
grid-template-columns:repeat(3,1fr);
gap:22px;
align-items:stretch;
}

.card{
background:linear-gradient(145deg,rgba(17,26,43,.96),rgba(24,36,58,.78));
backdrop-filter:blur(10px);
padding:25px;
border-radius:14px;
border:1px solid var(--border);
transition:.3s;
position:relative;
overflow:hidden;
box-shadow:0 12px 35px rgba(0,0,0,.12);
}

.card:hover{
transform:translateY(-6px);
border-color:rgba(96,165,250,.5);
background:var(--surface-light);
}

.card::after{
content:"";
position:absolute;
width:120px;
height:120px;
right:-65px;
top:-65px;
border-radius:50%;
background:rgba(96,165,250,.07);
transition:transform .4s;
}

.card:hover::after{
transform:scale(2.2);
}

.card-icon{
display:inline-flex;
align-items:center;
justify-content:center;
width:58px;
height:58px;
border-radius:16px;
background:rgba(96,165,250,.09);
border:1px solid var(--border);
box-shadow:0 0 22px rgba(96,165,250,.12);
font-size:2rem;
margin-bottom:15px;
}

.card h3{
font-family:'Montserrat',sans-serif;
font-size:1.05rem;
margin-bottom:10px;
display:flex;
align-items:center;
gap:10px;
}

.card h3::after{
content:"";
flex:1;
height:1px;
background:linear-gradient(90deg,rgba(96,165,250,.35),transparent);
}

.card p{
color:var(--muted);
font-size:.9rem;
line-height:1.8;
}

/* SKILLS */

.skills-grid{
display:grid;
grid-template-columns:repeat(2,1fr);
gap:25px;
}

.skill-box{
background:linear-gradient(145deg,rgba(17,26,43,.96),rgba(24,36,58,.78));
padding:25px;
border-radius:14px;
border:1px solid var(--border);
box-shadow:0 12px 35px rgba(0,0,0,.12);
}

.skill-box h3{
color:var(--blue);
margin-bottom:18px;
font-family:'Montserrat',sans-serif;
display:flex;
align-items:center;
gap:10px;
}

.skill-box h3::after{
content:"";
flex:1;
height:1px;
background:linear-gradient(90deg,rgba(96,165,250,.35),transparent);
}

.skill-list{
display:flex;
flex-wrap:wrap;
gap:10px;
}

.skill-tag{
padding:9px 14px;
border-radius:999px;
background:rgba(96,165,250,.1);
color:#bfdbfe;
font-size:.83rem;
border:1px solid rgba(96,165,250,.18);
transition:.25s;
}

.skill-tag:hover{
transform:translateY(-3px);
background:rgba(96,165,250,.2);
}

/* ACHIEVEMENTS */

.achievement-card{
border-top:3px solid var(--gold);
}

.achievement-card:nth-child(2){
border-top-color:var(--purple);
}

.achievement-card:nth-child(3){
border-top-color:var(--green);
}

.achievement-card:nth-child(4){
border-top-color:var(--orange);
}

/* PROJECTS */

.project-card{
min-height:230px;
}

.project-card:nth-child(1){
border-top:3px solid var(--green);
}

.project-card:nth-child(2){
border-top:3px solid var(--orange);
}

.project-card:nth-child(3){
border-top:3px solid var(--purple);
}

.project-card:nth-child(4){
border-top:3px solid var(--blue);
}

.project-type{
display:inline-block;
margin-top:18px;
padding:7px 11px;
border-radius:999px;
background:rgba(96,165,250,.09);
border:1px solid rgba(96,165,250,.18);
color:var(--blue);
font-size:.78rem;
font-weight:600;
}

/* HOBBIES WITH PHOTOS */

.hobby-card{
padding:0;
overflow:hidden;
}

.hobby-card:nth-child(1){
border-top:3px solid var(--gold);
}

.hobby-card:nth-child(2){
border-top:3px solid var(--pink);
}

.hobby-card:nth-child(3){
border-top:3px solid var(--green);
}

.hobby-image{
width:100%;
height:260px;
object-fit:cover;
display:block;
transition:transform .5s;
}

.hobby-card:hover .hobby-image{
transform:scale(1.05);
}

.hobby-content{
padding:25px;
}

.hobby-content .card-icon{
margin-bottom:15px;
}

.hobby-content h3{
font-family:'Montserrat',sans-serif;
font-size:1.05rem;
margin-bottom:10px;
}

.hobby-content p{
color:var(--muted);
font-size:.9rem;
line-height:1.8;
}

/* GOALS */

.goal-content{
background:linear-gradient(135deg,#111a2b,#17243b);
border:1px solid var(--border);
padding:40px;
border-radius:16px;
text-align:center;
position:relative;
overflow:hidden;
box-shadow:0 20px 60px rgba(96,165,250,.08);
}

.goal-content::before{
content:"✦";
position:absolute;
top:12px;
right:25px;
color:rgba(96,165,250,.25);
font-size:3rem;
}

.goal-content h3{
font-family:'Montserrat',sans-serif;
font-size:1.5rem;
margin-bottom:15px;
}

.goal-content p{
color:var(--muted);
max-width:700px;
margin:auto;
}

/* MOTTO */

#motto{
text-align:center;
}

.motto-box{
max-width:850px;
margin:auto;
padding:45px 30px;
background:linear-gradient(145deg,var(--surface),#17243b);
border:1px solid var(--border);
border-radius:16px;
box-shadow:0 12px 35px rgba(0,0,0,.12);
}

.motto-box blockquote{
font-family:'Playfair Display',serif;
font-size:clamp(1.5rem,4vw,2.3rem);
line-height:1.5;
color:var(--text);
}

.motto-box p{
color:var(--gold);
margin-top:20px;
font-weight:600;
}

/* CONTACT */

.contact-container{
display:grid;
grid-template-columns:repeat(2,1fr);
gap:22px;
}

.contact-card{
display:flex;
align-items:center;
gap:18px;
background:linear-gradient(120deg,var(--surface),#141f33);
padding:25px;
border-radius:12px;
border:1px solid var(--border);
transition:.3s;
position:relative;
overflow:hidden;
}

.contact-card:hover{
border-color:var(--blue);
transform:translateY(-4px);
}

.contact-icon{
font-size:1.8rem;
}

.contact-card h3{
font-size:.95rem;
margin-bottom:5px;
}

.contact-card p{
color:var(--muted);
font-size:.9rem;
overflow-wrap:anywhere;
}

/* FOOTER */

footer{
padding:25px 0;
text-align:center;
border-top:1px solid var(--border);
color:var(--muted);
font-size:.85rem;
background:rgba(8,13,25,.55);
}

footer span{
color:var(--blue);
}

/* SCROLL FEATURES */

.scroll-progress{
position:fixed;
top:0;
left:0;
height:3px;
width:0;
background:linear-gradient(90deg,var(--blue),var(--purple),var(--cyan));
z-index:2000;
box-shadow:0 0 12px rgba(96,165,250,.7);
}

.back-to-top{
position:fixed;
right:25px;
bottom:25px;
width:46px;
height:46px;
border:1px solid rgba(96,165,250,.35);
border-radius:50%;
background:var(--surface-light);
color:var(--text);
font-size:1.2rem;
cursor:pointer;
opacity:0;
visibility:hidden;
transform:translateY(10px);
transition:.3s;
z-index:1500;
box-shadow:0 8px 25px rgba(0,0,0,.3);
}

.back-to-top.show{
opacity:1;
visibility:visible;
transform:translateY(0);
}

.back-to-top:hover{
background:var(--blue);
color:#08111f;
}

/* ANIMATIONS */

.reveal{
opacity:0;
transform:translateY(24px);
transition:opacity .7s ease,transform .7s ease;
}

.reveal.visible{
opacity:1;
transform:translateY(0);
}

@keyframes fadeUp{
from{
opacity:0;
transform:translateY(25px);
}
to{
opacity:1;
transform:translateY(0);
}
}

@keyframes gradientMove{
to{
background-position:200% center;
}
}

/* RESPONSIVE */

@media(max-width:900px){
.nav-links{
gap:12px;
}

.nav-links a{
font-size:.75rem;
}

.about-content{
gap:30px;
}

.about-image{
flex-basis:280px;
}

.card-container{
grid-template-columns:repeat(2,1fr);
}
}

@media(max-width:700px){
nav{
flex-direction:column;
padding:15px 0;
}

.nav-links{
justify-content:center;
gap:12px;
}

section{
padding:75px 0;
}

#home{
padding-top:160px;
}

.about-content{
flex-direction:column;
}

.about-image{
width:100%;
max-width:350px;
flex-basis:auto;
}

.about-image img{
height:380px;
}

.about-details,
.skills-grid,
.card-container,
.contact-container{
grid-template-columns:1fr;
}

.button-outline{
margin-left:0;
margin-top:12px;
}

.goal-content{
padding:30px 20px;
}

.hobby-image{
height:230px;
}

.about-image::before{
inset:-7px 7px 7px -7px;
}

.back-to-top{
right:15px;
bottom:15px;
}

.section-label{
font-size:.72rem;
letter-spacing:2px;
}

.section-description{
padding-left:12px;
}
}

@media(prefers-reduced-motion:reduce){
*,
*::before,
*::after{
scroll-behavior:auto!important;
animation-duration:.01ms!important;
transition-duration:.01ms!important;
}

.reveal{
opacity:1;
transform:none;
}
}
</style>
</head>

<body>

<div class="scroll-progress" id="scrollProgress"></div>

<header>
<div class="container">
<nav>
<a href="#home" class="logo">ZJCA.</a>

<ul class="nav-links">
<li><a href="#home">Home</a></li>
<li><a href="#about">About</a></li>
<li><a href="#education">Education</a></li>
<li><a href="#skills">Skills</a></li>
<li><a href="#achievements">Achievements</a></li>
<li><a href="#projects">Projects</a></li>
<li><a href="#hobbies">Hobbies</a></li>
<li><a href="#contact">Contact</a></li>
</ul>
</nav>
</div>
</header>

<!-- HOME -->

<section id="home">
<div class="container">
<div class="home-content">

<span class="home-tag">WELCOME TO MY PORTFOLIO</span>

<h1>Hello, I'm <span class="highlight">Zechariah Josh Acuna.</span></h1>

<p>
A Bachelor of Science in Information Technology student at the University of the Cordilleras, majoring in Networking and Security. I am passionate about learning technology, developing my skills, and exploring new opportunities.
</p>

<a href="#about" class="button">Explore My Portfolio</a>
<a href="#contact" class="button-outline">Contact Me</a>

</div>
</div>
</section>

<!-- ABOUT -->

<section id="about">
<div class="container">

<p class="section-label">01 / ABOUT ME</p>
<h2 class="section-title">Get to Know Me</h2>

<div class="about-content">

<div class="about-image">
<img src="./04f025fc-a3b2-4e39-9aa5-e00331e137df.jpg" alt="Portrait of Zechariah Josh Acuna">
</div>

<div class="about-text">

<p>
My name is Zechariah Josh Acuna, and I am currently a first-year Bachelor of Science in Information Technology student at the University of the Cordilleras, majoring in Networking and Security.
</p>

<p>
I am interested in technology, programming, computer systems, and networking. I enjoy learning new things, improving my abilities, and challenging myself through different experiences.
</p>

<p>
Throughout my academic journey, I have consistently received academic honors during Junior High School. These achievements reflect my dedication, perseverance, and commitment to learning.
</p>

<p>
I believe that continuous learning, discipline, and determination are important in achieving personal and professional growth.
</p>

<div class="about-details">

<div class="detail-item">
<strong>FULL NAME</strong>
<span>Zechariah Josh Acuna</span>
</div>

<div class="detail-item">
<strong>COURSE</strong>
<span>BS Information Technology</span>
</div>

<div class="detail-item">
<strong>UNIVERSITY</strong>
<span>University of the Cordilleras</span>
</div>

<div class="detail-item">
<strong>MAJOR</strong>
<span>Networking and Security</span>
</div>

</div>
</div>
</div>
</div>
</section>

<!-- EDUCATION -->

<section id="education">
<div class="container">

<p class="section-label">02 / EDUCATION</p>
<h2 class="section-title">My Educational Background</h2>

<p class="section-description">
My academic journey and educational experiences.
</p>

<div class="timeline">

<div class="timeline-item">
<h3>College</h3>
<p class="school">University of the Cordilleras</p>
<p>Bachelor of Science in Information Technology (BSIT)</p>
<p>Major in Networking and Security</p>
<p>First Year</p>
<span class="timeline-date">2026 – Present</span>
</div>

<div class="timeline-item">
<h3>High School</h3>
<p class="school">Benguet National High School</p>
<p>Senior High School – Science, Technology, Engineering, and Mathematics (STEM) Strand</p>
<p>Junior High School – Completed with consistent academic honors.</p>
<span class="timeline-date">Completed 2026</span>
</div>

</div>
</div>
</section>

<!-- SKILLS -->

<section id="skills">
<div class="container">

<p class="section-label">03 / MY SKILLS</p>
<h2 class="section-title">Skills and Abilities</h2>

<p class="section-description">
Skills and abilities that I continue to develop through education and experience.
</p>

<div class="skills-grid">

<div class="skill-box">
<h3>Technical Skills</h3>

<div class="skill-list">
<span class="skill-tag">Programming Fundamentals</span>
<span class="skill-tag">Computer Troubleshooting</span>
<span class="skill-tag">Networking Fundamentals</span>
</div>
</div>

<div class="skill-box">
<h3>Personal Skills</h3>

<div class="skill-list">
<span class="skill-tag">Problem-Solving</span>
<span class="skill-tag">Critical Thinking</span>
<span class="skill-tag">Adaptability</span>
<span class="skill-tag">Teamwork</span>
</div>
</div>

</div>
</div>
</section>

<!-- ACHIEVEMENTS -->

<section id="achievements">
<div class="container">

<p class="section-label">04 / ACHIEVEMENTS</p>
<h2 class="section-title">My Achievements</h2>

<p class="section-description">
Experiences and accomplishments that have contributed to my personal and academic growth.
</p>

<div class="card-container">

<div class="card achievement-card">
<div class="card-icon">🏅</div>
<h3>Academic Honors</h3>
<p>Consistent academic honors recipient throughout Junior High School and Senior High School.</p>
</div>

<div class="card achievement-card">
<div class="card-icon">♟️</div>
<h3>Chess Club President</h3>
<p>Served as the former President of the Benguet National High School Chess Club.</p>
</div>

<div class="card achievement-card">
<div class="card-icon">🏆</div>
<h3>Chess Varsity Trainee</h3>
<p>Accepted as a chess varsity trainee at the University of the Cordilleras.</p>
</div>

<div class="card achievement-card">
<div class="card-icon">🔬</div>
<h3>Academic Competitions</h3>
<p>Participated in Science and Mathematics Month competitions and received awards.</p>
</div>

</div>
</div>
</section>

<!-- PROJECTS -->

<section id="projects">
<div class="container">

<p class="section-label">05 / MY WORK</p>
<h2 class="section-title">My Projects</h2>

<p class="section-description">
Programming activities and personal projects that demonstrate my developing technical skills.
</p>

<div class="card-container">

<div class="card project-card">
<div class="card-icon">🐾</div>
<h3>Pet Simulator</h3>
<p>A Python-based virtual pet simulator using classes, user inputs, and decision-making structures to manage a pet's hunger, happiness, and energy levels.</p>
<span class="project-type">Python / Object-Oriented Programming</span>
</div>

<div class="card project-card">
<div class="card-icon">🐷</div>
<h3>Piggy Bank</h3>
<p>A Python program that simulates a simple banking system with features for checking balance, depositing money, and withdrawing funds.</p>
<span class="project-type">Python / Functions</span>
</div>

<div class="card project-card">
<div class="card-icon">💼</div>
<h3>Payroll System</h3>
<p>A Python-based payroll system that collects employee information, processes gross income, and performs payroll-related calculations using functions.</p>
<span class="project-type">Python / Functions</span>
</div>

<div class="card project-card">
<div class="card-icon">🌐</div>
<h3>Personal Portfolio</h3>
<p>A responsive personal website that showcases my background, education, skills, achievements, interests, and projects using HTML and CSS.</p>
<span class="project-type">HTML / CSS / Web Development</span>
</div>

</div>
</div>
</section>

<!-- HOBBIES WITH PHOTOS -->

<section id="hobbies">
<div class="container">

<p class="section-label">06 / INTERESTS</p>
<h2 class="section-title">My Hobbies and Interests</h2>

<p class="section-description">
Activities that I enjoy doing during my free time.
</p>

<div class="card-container">

<!-- CHESS -->

<div class="card hobby-card">

<img src="images/chess.jpg"
alt="Playing chess during a tournament"
loading="lazy"
class="hobby-image">

<div class="hobby-content">

<div class="card-icon">♟️</div>

<h3>Playing Chess</h3>

<p>
I enjoy playing chess because it helps me develop strategic thinking, patience, concentration, and problem-solving skills. I also enjoy participating in chess competitions and learning from other players.
</p>

</div>
</div>

<!-- DRUMS -->

<div class="card hobby-card">

<img src="images/drums.jpg"
alt="Playing drums"
loading="lazy"
class="hobby-image">

<div class="hobby-content">

<div class="card-icon">🥁</div>

<h3>Playing Musical Instruments</h3>

<p>
I enjoy playing musical instruments, especially drums. Music allows me to express creativity, develop discipline, and participate in musical activities.
</p>

</div>
</div>

<!-- HIKING -->

<div class="card hobby-card">

<img src="images/hiking.jpg"
alt="Exploring a mountain landscape while hiking"
loading="lazy"
class="hobby-image">

<div class="hobby-content">

<div class="card-icon">🏔️</div>

<h3>Hiking</h3>

<p>
I enjoy hiking, exploring nature, and experiencing outdoor adventures. It allows me to appreciate the beauty of the environment and enjoy time outdoors.
</p>

</div>
</div>

</div>
</div>
</section>

<!-- GOALS -->

<section id="goals">
<div class="container">

<p class="section-label">07 / FUTURE PLANS</p>
<h2 class="section-title">My Goals</h2>

<div class="goal-content">

<h3>Building My Future in Technology</h3>

<p>
My goal is to become a skilled IT professional with strong knowledge in networking, cybersecurity, and computer systems. I aim to continuously improve my programming and technical abilities, gain practical experience, and use technology to develop solutions that can help others.
</p>

</div>
</div>
</section>

<!-- MOTTO -->

<section id="motto">
<div class="container">

<p class="section-label">08 / PERSONAL MOTTO</p>
<h2 class="section-title">Words to Live By</h2>

<div class="motto-box">

<blockquote>
"I can do all things through Christ who strengthens me."
</blockquote>

<p>Philippians 4:13</p>

</div>
</div>
</section>

<!-- CONTACT -->

<section id="contact">
<div class="container">

<p class="section-label">09 / GET IN TOUCH</p>
<h2 class="section-title">Contact Me</h2>

<p class="section-description">
Feel free to connect with me through my social media account or email.
</p>

<div class="contact-container">

<a href="https://www.facebook.com/"
target="_blank"
rel="noopener noreferrer"
class="contact-card">

<div class="contact-icon">📘</div>

<div>
<h3>Facebook</h3>
<p>Zechariah Josh Acuna</p>
</div>

</a>

<a href="mailto:zechariahjoshacuna@gmail.com"
class="contact-card">

<div class="contact-icon">📧</div>

<div>
<h3>Email</h3>
<p>zechariahjoshacuna@gmail.com</p>
</div>

</a>

</div>
</div>
</section>

<!-- FOOTER -->

<footer>
<div class="container">
<p>© 2026 <span>Zechariah Josh Acuna</span>. All Rights Reserved.</p>
</div>
</footer>

<button class="back-to-top" id="backToTop" aria-label="Back to top">↑</button>

<!-- JAVASCRIPT -->

<script>

const progressBar = document.getElementById('scrollProgress');
const backToTop = document.getElementById('backToTop');
const navLinks = document.querySelectorAll('.nav-links a');

function updateScrollEffects(){

const scrollable = document.documentElement.scrollHeight - window.innerHeight;

const progress = scrollable > 0
? (window.scrollY / scrollable) * 100
: 0;

progressBar.style.width = progress + '%';

backToTop.classList.toggle('show', window.scrollY > 400);

let current = 'home';

document.querySelectorAll('body > section[id]').forEach(section => {

if(window.scrollY >= section.offsetTop - 150){
current = section.id;
}

});

navLinks.forEach(link => {

link.classList.toggle(
'active',
link.getAttribute('href') === '#' + current
);

});

}

document.querySelectorAll(
'section,.card,.skill-box,.timeline-item,.contact-card,.detail-item'
).forEach(element => {

element.classList.add('reveal');

});

const revealObserver = new IntersectionObserver(entries => {

entries.forEach(entry => {

if(entry.isIntersecting){

entry.target.classList.add('visible');

revealObserver.unobserve(entry.target);

}

});

},{threshold:.12});

document.querySelectorAll('.reveal').forEach(element => {
revealObserver.observe(element);
});

window.addEventListener('scroll', updateScrollEffects);
window.addEventListener('resize', updateScrollEffects);

backToTop.addEventListener('click', () => {

window.scrollTo({
top:0,
behavior:'smooth'
});

});

updateScrollEffects();

</script>

</body>
</html>
