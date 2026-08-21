<!DOCTYPE html>
<html lang="en">
<head>
<meta charset="UTF-8">
<meta name="viewport" content="width=device-width, initial-scale=1.0">
<title>Web Development Academy</title>
<style>
*{box-sizing:border-box;margin:0;padding:0}
body{font-family:Arial,sans-serif;background:#eef5ff;color:#172033}
header{min-height:100vh;background:linear-gradient(135deg,#0878d1cc,#142b68dd),url("https://static.vecteezy.com/system/resources/thumbnails/001/431/537/small/modern-eleganct-blue-background-free-vector.jpg") center/cover;display:flex;align-items:center;justify-content:center;text-align:center;color:white;padding:30px}
.hero{max-width:900px}.hero h1{font-size:clamp(40px,7vw,78px);margin-bottom:18px}.hero p{font-size:20px;line-height:1.7}.btn{border:0;border-radius:12px;padding:14px 25px;margin:10px;font-size:17px;cursor:pointer;background:white;color:#075ca8;font-weight:bold}.btn.primary{background:#08a9ff;color:white}.btn:hover{transform:translateY(-2px)}
section{padding:60px 7%;max-width:1200px;margin:auto}.intro{text-align:center}.cards{display:grid;grid-template-columns:repeat(auto-fit,minmax(230px,1fr));gap:20px;margin-top:30px}.card{background:white;padding:28px;border-radius:18px;box-shadow:0 8px 25px #0001}.card h3{margin:12px 0;color:#096bbd}.card p{line-height:1.6}
#info,#academy{display:none}.formbox{max-width:600px;margin:auto;background:white;padding:30px;border-radius:20px;box-shadow:0 8px 30px #0002}label{display:block;margin-top:15px;font-weight:bold}input,select{width:100%;padding:13px;margin-top:7px;border:1px solid #ccd6e5;border-radius:9px;font-size:16px}
.language{display:none;min-height:100vh;padding:45px 7%}.language.html{background:linear-gradient(135deg,#e7f4ff,#fff)}.language.css{background:linear-gradient(135deg,#fff0e6,#fff)}.language.js{background:linear-gradient(135deg,#fffde0,#fff)}
.langhead{display:flex;justify-content:space-between;align-items:center;gap:15px;flex-wrap:wrap;margin-bottom:25px}.langhead h2{font-size:38px}
.levelbar{display:flex;gap:8px;overflow:auto;padding:10px 0 20px}.levelbar button{white-space:nowrap;padding:10px 15px;border:0;border-radius:8px;cursor:pointer;background:#d7e7f7}.levelbar button.active{background:#0878d1;color:#fff}
.lesson{background:white;border-radius:20px;padding:30px;box-shadow:0 8px 30px #0001}.lesson h3{font-size:28px;margin-bottom:12px}.lesson p,.lesson li{line-height:1.7}.lesson ul{margin:10px 0 20px 25px}.code{background:#101827;color:#d8e8ff;padding:20px;border-radius:12px;overflow:auto;margin:18px 0;font-family:Consolas,monospace;white-space:pre-wrap}.output{border:2px dashed #8ba9c7;padding:22px;border-radius:12px;margin:18px 0;background:#fafcff}.output h1{font-size:30px}.taggrid{display:grid;grid-template-columns:repeat(auto-fit,minmax(180px,1fr));gap:10px;margin-top:15px}.tag{padding:12px;background:#edf6ff;border-radius:8px;font-family:monospace}.nav{display:flex;justify-content:space-between;margin-top:25px;gap:10px}
footer{text-align:center;padding:30px;background:#12233e;color:white}
@media(max-width:600px){section{padding:40px 5%}.lesson{padding:20px}.hero p{font-size:17px}}
</style>
</head>
<body>

<header id="home">
<div class="hero">
<h1>Welcome to Our Website</h1>
<p>Learn HTML, CSS and JavaScript from the basic concepts to advanced web development — step by step, with code, explanations and visible output.</p>
<button class="btn primary" onclick="showInfo()">Start Full Course</button>
</div>
</header>

<section class="intro">
<h2>What Will You Learn?</h2>
<div class="cards">
<div class="card"><h3>HTML</h3><p>Build the structure of webpages using elements, tags, attributes, forms, tables, media and semantic HTML.</p></div>
<div class="card"><h3>CSS</h3><p>Learn colors, layouts, Flexbox, Grid, responsive design, animations and modern styling.</p></div>
<div class="card"><h3>JavaScript</h3><p>Learn variables, conditions, loops, functions, events, DOM manipulation and interactive websites.</p></div>
</div>
</section>

<section id="info">
<div class="formbox">
<h2>Start Your Learning Journey</h2>
<p style="margin-top:8px">Fill in your basic details to continue.</p>
<label>Name</label><input id="name" placeholder="Enter your name">
<label>Learning Level</label><select id="experience"><option>Complete Beginner</option><option>Basic Knowledge</option><option>Intermediate</option></select>
<label>Choose Your Goal</label><select id="goal"><option>Learn Web Development</option><option>Build Websites</option><option>Become a Developer</option></select>
<button class="btn primary" onclick="openAcademy()">Continue</button>
</div>
</section>

<section id="academy">
<div class="formbox">
<h2>Choose a Language</h2>
<p style="margin:10px 0 20px">Your selected language will open in its own learning environment.</p>
<button class="btn primary" onclick="openLang('html')">HTML</button>
<button class="btn" onclick="openLang('css')">CSS</button>
<button class="btn" onclick="openLang('js')">JavaScript</button>
</div>
</section>

<div id="htmlCourse" class="language html">
<div class="langhead"><h2>HTML Complete Course</h2><button class="btn" onclick="backHome()">Home</button></div>
<div id="htmlLevels" class="levelbar"></div><div id="htmlLesson" class="lesson"></div>
</div>

<div id="cssCourse" class="language css">
<div class="langhead"><h2>CSS Complete Course</h2><button class="btn" onclick="backHome()">Home</button></div>
<div class="lesson"><h3>CSS Roadmap</h3><p>CSS lessons are prepared for the next course section: selectors, colors, box model, Flexbox, Grid, responsive design, transitions, animations and projects.</p></div>
</div>

<div id="jsCourse" class="language js">
<div class="langhead"><h2>JavaScript Complete Course</h2><button class="btn" onclick="backHome()">Home</button></div>
<div class="lesson"><h3>JavaScript Roadmap</h3><p>JavaScript lessons are prepared for the next course section: variables, data types, operators, conditions, loops, functions, arrays, objects, events, DOM and projects.</p></div>
</div>

<footer>Web Development Academy • Learn • Practice • Build</footer>

<script>
const lessons=[
["HTML Introduction","HTML stands for HyperText Markup Language. It gives a webpage its structure. HTML is not a programming language; it is a markup language.","<h1>Hello World</h1>\\n<p>My first webpage.</p>","<h1>Hello World</h1><p>My first webpage.</p>","Learn what HTML is and why webpages need structure."],
["Document Structure","A normal HTML document contains <!DOCTYPE html>, html, head and body. The head stores page information; the body contains visible content.","<!DOCTYPE html>\\n<html>\\n<head><title>My Page</title></head>\\n<body>\\n  <h1>My Website</h1>\\n</body>\\n</html>","<h1>My Website</h1>","The browser reads this structure to create the webpage."],
["Headings & Paragraphs","Use h1 to h6 for headings and p for paragraphs. Use headings in a logical order.","<h1>Main Heading</h1>\\n<h2>Sub Heading</h2>\\n<p>This is a paragraph.</p>","<h1>Main Heading</h1><h2>Sub Heading</h2><p>This is a paragraph.</p>","Practice creating a small article."],
["Text Formatting","Common text elements include strong, b, em, i, mark, small, del, ins, sub and sup.","<strong>Important</strong>\\n<em>Emphasis</em>\\n<mark>Highlighted</mark>\\nH<sub>2</sub>O","<strong>Important</strong> &nbsp; <em>Emphasis</em> &nbsp; <mark>Highlighted</mark><br>H<sub>2</sub>O","Use formatting only when it has a meaningful purpose."],
["Links","The a element creates links. href contains the destination.","<a href='https://example.com'>Visit Example</a>","<a href='https://example.com'>Visit Example</a>","Try linking to another page."],
["Images","The img element displays an image. src is the image address and alt describes it.","<img src='https://static.vecteezy.com/system/resources/thumbnails/001/431/537/small/modern-eleganct-blue-background-free-vector.jpg' alt='Blue background' width='300'>","<img src='https://static.vecteezy.com/system/resources/thumbnails/001/431/537/small/modern-eleganct-blue-background-free-vector.jpg' alt='Blue background' width='300'>","Always provide useful alt text."],
["Lists","Use ul for unordered lists, ol for ordered lists and li for list items.","<ul>\\n<li>HTML</li>\\n<li>CSS</li>\\n<li>JavaScript</li>\\n</ul>","<ul><li>HTML</li><li>CSS</li><li>JavaScript</li></ul>","Create a list of five things you want to learn."],
["Tables","Tables use table, tr, th and td. Use thead, tbody and tfoot when appropriate.","<table border='1'><tr><th>Name</th><th>Language</th></tr><tr><td>VJ</td><td>HTML</td></tr></table>","<table border='1' cellpadding='8'><tr><th>Name</th><th>Language</th></tr><tr><td>VJ</td><td>HTML</td></tr></table>","Build a simple student table."],
["Forms","Forms collect user input. Important elements include form, label, input, textarea, select and button.","<form>\\n<label>Name</label>\\n<input type='text' placeholder='Your name'>\\n<button>Submit</button>\\n</form>","<label>Name</label><br><input placeholder='Your name'><button>Submit</button>","Connect labels with inputs for accessible forms."],
["Input Types","HTML provides many input types: text, password, email, number, date, time, checkbox, radio, file, range, color, url, tel, search, submit and reset.","<input type='email' placeholder='Email'>\\n<input type='date'>\\n<input type='checkbox'> I agree","<input type='email' placeholder='Email'><br><input type='date'><br><label><input type='checkbox'> I agree</label>","Try three different input types."],
["Audio & Video","audio and video can embed media. Use controls so users can play, pause and control volume.","<audio controls src='audio.mp3'></audio>\\n<video controls width='300' src='video.mp4'></video>","Audio/video controls appear when valid media files are supplied.","Use source elements when you need multiple formats."],
["Semantic HTML","Semantic elements describe meaning: header, nav, main, section, article, aside and footer.","<header>Header</header>\\n<nav>Navigation</nav>\\n<main><article>Article</article></main>\\n<footer>Footer</footer>","<header>Header</header><nav>Navigation</nav><main><article>Article</article></main><footer>Footer</footer>","Semantic structure improves readability and accessibility."],
["div & span","div is a generic block container; span is a generic inline container. They are useful when no semantic element fits.","<div>A block container</div>\\n<p>This is <span>inline text</span>.</p>","<div>A block container</div><p>This is <span>inline text</span>.</p>","Use semantic elements when they describe the content."],
["Global Attributes","Common global attributes include id, class, title, style, hidden, lang, tabindex and data-* attributes.","<p id='intro' class='note' title='Information'>Hello</p>","<p id='intro' class='note' title='Information'>Hello</p>","Attributes provide extra information or hooks for CSS and JavaScript."],
["Meta & SEO Basics","Meta elements provide information about the page. Important examples include charset and viewport.","<meta charset='UTF-8'>\\n<meta name='viewport' content='width=device-width, initial-scale=1.0'>\\n<meta name='description' content='Learn HTML'>","These elements affect document metadata rather than appearing as normal page content.","Write a useful page title and description."],
["HTML Entities","Entities represent reserved or special characters such as &lt;, &gt;, &amp;, &copy; and &nbsp;.","<p>&lt;h1&gt;Hello&lt;/h1&gt;</p>\\n<p>&copy; 2026</p>","<p>&lt;h1&gt;Hello&lt;/h1&gt;</p><p>&copy; 2026</p>","Use entities when a character would otherwise be interpreted as HTML."],
["Accessibility Basics","Accessibility helps more people use websites. Use alt text, labels, semantic elements, clear headings and keyboard-friendly controls.","<label for='email'>Email</label>\\n<input id='email' type='email' aria-describedby='hint'>\\n<small id='hint'>Enter your email.</small>","<label for='email'>Email</label><br><input id='email' type='email'><br><small>Enter your email.</small>","Good HTML is meaningful, structured and accessible."],
["Advanced Forms","Use fieldset, legend, required, min, max, pattern, autocomplete and other validation features appropriately.","<fieldset><legend>Account</legend>\\n<label>Email <input type='email' required></label>\\n</fieldset>","<fieldset><legend>Account</legend><label>Email <input type='email' required></label></fieldset>","Browser validation can help users before data is submitted."],
["Responsive Images","picture and source allow different images for different conditions; srcset and sizes help browsers choose an appropriate image.","<picture>\\n<source media='(min-width:800px)' srcset='large.jpg'>\\n<img src='small.jpg' alt='Example'>\\n</picture>","The browser chooses an appropriate source when matching files exist.","Responsive images can improve performance."],
["HTML Project","Build a complete profile page using headings, paragraphs, image, links, lists, table and form.","<h1>My Profile</h1>\\n<img src='profile.jpg' alt='Profile photo'>\\n<p>Hello! I am learning web development.</p>\\n<a href='#contact'>Contact</a>","<h1>My Profile</h1><p>Hello! I am learning web development.</p><a href='#contact'>Contact</a>","Combine everything you have learned into one webpage."],
["Advanced Project","Create a multi-section learning website using semantic HTML, navigation, forms, media and accessible structure.","<header>My Academy</header>\\n<nav>Home | Courses | Contact</nav>\\n<main><section><h1>Learn Web Development</h1></section></main>\\n<footer>2026 Academy</footer>","<header>My Academy</header><nav>Home | Courses | Contact</nav><main><section><h1>Learn Web Development</h1></section></main><footer>2026 Academy</footer>","This is the foundation for larger real-world websites."]
];

let current=0;
function showInfo(){document.getElementById('info').style.display='block';document.getElementById('info').scrollIntoView({behavior:'smooth'})}
function openAcademy(){document.getElementById('info').style.display='none';document.getElementById('academy').style.display='block';document.getElementById('academy').scrollIntoView({behavior:'smooth'})}
function openLang(lang){
document.getElementById('academy').style.display='none';
document.querySelectorAll('.language').forEach(x=>x.style.display='none');
document.getElementById(lang+'Course').style.display='block';
if(lang==='html'){buildLevels();renderLesson();}
window.scrollTo(0,0)
}
function buildLevels(){
const bar=document.getElementById('htmlLevels');bar.innerHTML='';
lessons.forEach((x,i)=>{let b=document.createElement('button');b.textContent='Level '+(i+1);b.onclick=()=>{current=i;renderLesson()};bar.appendChild(b)})
}
function renderLesson(){
document.querySelectorAll('#htmlLevels button').forEach((b,i)=>b.classList.toggle('active',i===current));
let l=lessons[current];
document.getElementById('htmlLesson').innerHTML=`
<h3>Level ${current+1}: ${l[0]}</h3>
<p>${l[1]}</p>
<h4 style="margin-top:20px">Code</h4>
<pre class="code">${escapeHtml(l[2])}</pre>
<h4>Output / Result</h4>
<div class="output">${l[3]}</div>
<h4>What to Remember</h4><p>${l[4]}</p>
<div class="nav">
<button class="btn" onclick="prevLesson()" ${current===0?'disabled':''}>← Previous</button>
<button class="btn primary" onclick="nextLesson()">${current===lessons.length-1?'Finish':'Next Level →'}</button>
</div>`;
}
function prevLesson(){if(current>0){current--;renderLesson();document.getElementById('htmlCourse').scrollIntoView({behavior:'smooth'})}}
function nextLesson(){if(current<lessons.length-1){current++;renderLesson();document.getElementById('htmlCourse').scrollIntoView({behavior:'smooth'})}else alert('Congratulations! You completed the HTML roadmap!')}
function escapeHtml(s){return s.replaceAll('&','&amp;').replaceAll('<','&lt;').replaceAll('>','&gt;')}
function backHome(){document.querySelectorAll('.language').forEach(x=>x.style.display='none');document.getElementById('academy').style.display='block';window.scrollTo(0,0)}
</script>
</body>
</html>

