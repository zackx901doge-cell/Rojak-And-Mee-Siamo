# Rojak-And-Mee-Siamo<!DOCTYPE html>
<html lang="en">
<head>
<meta charset="UTF-8">
<meta name="viewport" content="width=device-width, initial-scale=1.0">
<title>Rojak & Mee Siam | Geylang Serai</title>

<style>
:root{
  --green:#0b5d1e;
  --gold:#c9a227;
  --bg:#fefcf9;
  --text:#222;
  --card-bg:#ffffff;
}

/* Reset */
*{box-sizing:border-box;margin:0;padding:0;font-family:"Segoe UI",Arial,sans-serif}

/* Body */
body{background:var(--bg);color:var(--text);line-height:1.7}

/* Headers */
h1,h2,h3{color:var(--green);margin-bottom:12px}
p{text-align:justify}

/* Header/Nav */
header{
  position:sticky;
  top:0;
  background:#fff;
  box-shadow:0 6px 20px rgba(0,0,0,.08);
  z-index:1000;
}
.nav{
  max-width:1200px;
  margin:auto;
  padding:18px 22px;
  display:flex;
  justify-content:space-between;
  align-items:center;
}
.logo{font-weight:800;font-size:1.4rem}
.menu-btn{font-size:1.6rem;display:none;cursor:pointer}
nav a{margin-left:26px;text-decoration:none;color:#222;font-weight:600}
nav a:hover{color:var(--green)}
@media(max-width:768px){
  .menu-btn{display:block}
  nav{
    position:absolute;top:70px;left:0;right:0;
    background:#fff;display:none;
    flex-direction:column;padding:20px
  }
  nav a{margin:12px 0}
  nav.show{display:flex}
}

/* Hero */
.hero{
  text-align:center;
  padding:120px 22px 80px;
  background:linear-gradient(rgba(0,0,0,.3), rgba(0,0,0,.3)), url('https://images.unsplash.com/photo-1589927986089-35812388d1a2?auto=format&fit=crop&w=1350&q=80') center/cover no-repeat;
  color:white;
}
.hero h1{font-size:2.8rem}
.hero span{color:var(--gold)}
.hero p{max-width:700px;margin:20px auto;font-size:1.1rem;color:white;line-height:1.8}

/* Sections */
section{max-width:1100px;margin:auto;padding:80px 22px}
.section-title{text-align:center;font-size:2.2rem;margin-bottom:10px}
.section-sub{text-align:center;color:#666;margin-bottom:45px}

/* Menu */
.menu-grid{display:grid;grid-template-columns:repeat(auto-fit,minmax(220px,1fr));gap:22px}
.card{
  background:var(--card-bg);
  padding:22px;
  border-radius:18px;
  box-shadow:0 15px 40px rgba(0,0,0,.08);
  transition:.3s ease;
}
.card:hover{transform:translateY(-5px)}
.price{margin-top:6px;font-weight:700;color:var(--green)}
.badge{
  display:inline-block;
  background:var(--green);
  color:white;
  padding:5px 10px;
  border-radius:20px;
  font-size:.75rem;
  margin-bottom:8px
}

/* Info / Review */
.box{
  background:var(--card-bg);
  padding:45px;
  border-radius:20px;
  box-shadow:0 18px 45px rgba(0,0,0,.08)
}
.stars{color:var(--gold);font-size:1.3rem;margin-bottom:12px}

/* Footer */
footer{background:var(--green);color:white;text-align:center;padding:26px;margin-top:60px}
</style>
</head>

<body>

<header>
  <div class="nav">
    <div class="logo">Rojak & Mee Siam</div>
    <div class="menu-btn" onclick="toggleMenu()">☰</div>
    <nav id="nav">
      <a href="#menu">Menu</a>
      <a href="#info">Info</a>
      <a href="#reviews">Reviews</a>
      <a href="#location">Location</a>
    </nav>
  </div>
</header>

<!-- Hero -->
<section class="hero">
  <h1>Rojak & <span>Mee Siam</span></h1>
  <p>Serving timeless flavours from Geylang Serai Market – a legacy hawker experience blending tradition with premium presentation.</p>
</section>

<!-- Menu -->
<section id="menu">
  <h2 class="section-title">Menu</h2>
  <p class="section-sub">Authentic & freshly prepared</p>
  <div class="menu-grid">
    <div class="card"><div class="badge">Morning Only • Limited</div><h3>Mee Siam</h3><div class="price">$4.00</div></div>
    <div class="card"><h3>Tepung Kosong</h3><div class="price">$1.00</div></div>
    <div class="card"><h3>Tepung Kelapa</h3><div class="price">$1.20</div></div>
    <div class="card"><h3>Tepung Sayur</h3><div class="price">$1.20</div></div>
    <div class="card"><h3>Tepung Telur</h3><div class="price">$1.60</div></div>
    <div class="card"><h3>Fish Ball</h3><div class="price">$1.00</div></div>
    <div class="card"><h3>Fish Cake</h3><div class="price">$1.60</div></div>
    <div class="card"><h3>Fish Fillet</h3><div class="price">$2.00</div></div>
    <div class="card"><h3>Sotong Kering</h3><div class="price">$2.00</div></div>
    <div class="card"><h3>Udang Tepung</h3><div class="price">$2.00</div></div>
    <div class="card"><h3>Udang Cake</h3><div class="price">$1.60</div></div>
    <div class="card"><h3>Paru Lembu</h3><div class="price">$2.00</div></div>
    <div class="card"><h3>Limpa Lembu</h3><div class="price">$2.00</div></div>
    <div class="card"><h3>Hati Lembu</h3><div class="price">$1.20</div></div>
    <div class="card"><h3>Ayam Cake</h3><div class="price">$1.60</div></div>
    <div class="card"><h3>Hot Dog</h3><div class="price">$0.80</div></div>
    <div class="card"><h3>Tempeh</h3><div class="price">$2.00</div></div>
    <div class="card"><h3>Tahu</h3><div class="price">$1.20</div></div>
    <div class="card"><h3>Ubi Kentang</h3><div class="price">$0.80 – $1.00</div></div>
    <div class="card"><h3>Wadeh Dal</h3><div class="price">$1.00</div></div>
  </div>
</section>

<!-- Info -->
<section id="info">
  <h2 class="section-title">Information</h2>
  <div class="box">
    <p>🕌 Closed every Friday from <b>12:30 PM – 2:00 PM</b> for prayer.</p>
    <p>🍠 Sweet potato rojak gravy with <b>unlimited refills</b>.</p>
    <p>🏨 Featured at The Fullerton Hotel.</p>
    <p>🇸🇬 Former Prime Minister Halimah Yacob’s husband dined here.</p>
    <p>📞 Contact: Yet to come.</p>
  </div>
</section>

<!-- Reviews -->
<section id="reviews">
  <h2 class="section-title">Customer Review</h2>
  <div class="box">
    <div class="stars">★★★★★</div>
    <p>A legacy Indian Rojak and Mee Siam stall that has existed for over 50 years. The sweet potato-based rojak gravy is authentic and nostalgic, while the Mamak-style Mee Siam is increasingly rare to find today. Long queues are a testament to its popularity.</p>
    <b>— Anonymous Customer</b>
  </div>
</section>

<!-- Location -->
<section id="location">
  <h2 class="section-title">Location</h2>
  <p class="section-sub">Visit us at:</p>
  <p style="text-align:center;font-weight:600">Geylang Serai Market & Food Centre<br>Level 2, #02-126</p>
</section>

<!-- Footer -->
<footer>© Rojak & Mee Siam • Legacy Hawker</footer>

<script>
function toggleMenu(){document.getElementById("nav").classList.toggle("show")}
</script>

</body>
</html>
