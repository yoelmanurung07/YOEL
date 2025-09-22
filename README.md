<!doctype html>
<html lang="id">
<head>
  <meta charset="utf-8"/>
  <meta name="viewport" content="width=device-width,initial-scale=1"/>
  <title>Permintaan Maaf Romantis 💖</title>
  <style>
    :root {
      --bg1: #ffdde1;
      --bg2: #ee9ca7;
      --accent: #ff4f81;
    }
    body, html {
      height: 100%;
      margin: 0;
      font-family: 'Segoe UI', sans-serif;
      background: linear-gradient(135deg, var(--bg1), var(--bg2));
      overflow: hidden;
    }
    .card {
      width: 90%;
      max-width: 420px;
      margin: auto;
      margin-top: 5vh;
      background: rgba(255,255,255,0.9);
      border-radius: 20px;
      box-shadow: 0 8px 40px rgba(0,0,0,0.15);
      padding: 20px;
      position: relative;
      text-align: center;
      z-index: 2;
    }
    h1 { color: #b4003b; font-size: 20px; margin: 10px 0; }
    p.lead { font-size: 14px; color: #444; }
    .gombal { margin: 14px 0; font-weight: bold; color: #ff2d55; }
    .apology { font-size: 15px; margin: 10px 0; }
    .funny { font-size: 13px; color: #555; }
    .controls {
      display: flex; flex-wrap: wrap; gap: 10px;
      justify-content: center; margin-top: 16px;
    }
    button {
      padding: 10px 14px;
      border-radius: 30px;
      border: none;
      font-weight: 600;
      font-size: 14px;
      cursor: pointer;
      background: var(--accent);
      color: #fff;
      animation: pulse 1.8s infinite;
      box-shadow: 0 4px 12px rgba(0,0,0,0.2);
      transition: transform 0.2s;
    }
    button:hover { transform: scale(1.1); }
    button.secondary {
      background: #fff;
      color: var(--accent);
      border: 2px solid var(--accent);
      animation: wiggle 2s infinite;
    }
    @keyframes pulse {
      0%, 100% { transform: scale(1); }
      50% { transform: scale(1.08); }
    }
    @keyframes wiggle {
      0%, 100% { transform: rotate(0deg); }
      25% { transform: rotate(2deg); }
      75% { transform: rotate(-2deg); }
    }
    /* Animasi love jatuh */
    .falling-heart {
      position: fixed;
      top: -20px;
      color: #ff2d55;
      font-size: 20px;
      opacity: 0.8;
      animation: fall linear forwards;
      z-index: 1;
    }
    @keyframes fall {
      from { transform: translateY(0) rotate(0deg); }
      to { transform: translateY(110vh) rotate(360deg); opacity: 0; }
    }
    iframe { border-radius: 12px; margin-top: 14px; }
    .bottom { font-size: 11px; color: #777; margin-top: 10px; }
  </style>
</head>
<body>
  <div class="card" id="card">
    <h1>💌 Permintaan Maaf untuk Ayang 💌</h1>
    <p class="lead">Aku tahu aku salah, tapi aku janji bakal bikin kamu tersenyum lagi 😘</p>

    <div class="gombal" id="gombal">Kamu itu kayak WiFi... bikin aku selalu konek ke hati kamu.</div>

    <div class="apology" id="apologyText">
      Maaf ya, <span id="namaSpan">Ayangku</span>. Aku nggak mau bikin kamu sedih lagi 💔  
    </div>
    <div class="funny" id="funnyLine">(Bonus: kupon pelukan unlimited kalau maafin aku 🤗)</div>

    <div style="margin:14px 0;">
      <input type="text" id="nama" placeholder="Nama ayangmu"
        style="padding:8px;border-radius:8px;border:1px solid #ddd;font-size:14px"/>
      <button class="secondary" id="personalize">Simpan Nama</button>
    </div>

    <div class="controls">
      <button id="playBtn">Putar Lagu Kita 🎶</button>
      <button id="surpriseBtn">Kejutan Lucu 😆</button>
      <button id="forgiveBtn">Maafin Aku ❤️</button>
      <button id="noBtn" class="secondary">Masih Marah 🙃</button>
    </div>

    <!-- Spotify: "Aku Milikmu" -->
    <iframe src="https://open.spotify.com/embed/track/5JESuE80fvausWHjcT9QVh?utm_source=generator&autoplay=1"
      width="100%" height="80" frameborder="0" allow="autoplay; clipboard-write; encrypted-media; picture-in-picture"></iframe>

    <div class="bottom">Dibuat penuh cinta sama kamu 💕</div>
  </div>

  <!-- Efek suara bubble/pop -->
  <audio id="popSound" src="https://www.fesliyanstudios.com/play-mp3/387" preload="auto"></audio>

  <script>
    const popSound = document.getElementById('popSound');
    function playPop(){ 
      popSound.currentTime = 0; 
      popSound.play(); 
    }

    const namaInput=document.getElementById('nama');
    const namaSpan=document.getElementById('namaSpan');
    document.getElementById('personalize').addEventListener('click',()=>{
      const v=namaInput.value.trim()||'Ayangku';
      namaSpan.textContent=v;
      playPop();
    });

    const gombalLines=[
      'Kamu itu kayak kopi pagi — bikin aku melek dan semangat tiap hari ☕❤️',
      'Kalau sayang itu pulsa, aku udah unlimited cuma buat kamu 📱💞',
      'Kamu kayak charger — tanpamu aku lowbat 😘🔋',
      'Setiap lihat kamu, aku lupa password... soalnya cuma inget kata sandi: "cinta" 🔐💖'
    ];
    function randomGombal(){
      document.getElementById('gombal').textContent=gombalLines[Math.floor(Math.random()*gombalLines.length)];
      playPop();
    }

    document.getElementById('playBtn').addEventListener('click',randomGombal);
    document.getElementById('surpriseBtn').addEventListener('click',()=>{
      document.getElementById('funnyLine').textContent="Kalau maafin aku, bonusnya aku traktir cilok seumur hidup 😆";
      playPop();
    });
    document.getElementById('forgiveBtn').addEventListener('click',()=>{
      document.getElementById('apologyText').textContent="Yeay! Kamu udah maafin aku ❤️ Aku janji bakal lebih sayang lagi!";
      playPop();
    });
    document.getElementById('noBtn').addEventListener('click',()=>{
      alert('Oke, aku bakal gombalin kamu lagi sampe luluh 😜');
      playPop();
    });

    // animasi hati jatuh terus-menerus
    function createHeart(){
      const heart=document.createElement('div');
      heart.className='falling-heart';
      heart.style.left=Math.random()*100+'vw';
      heart.style.animationDuration=2+Math.random()*3+'s';
      heart.textContent='💖';
      document.body.appendChild(heart);
      setTimeout(()=>heart.remove(),5000);
    }
    setInterval(createHeart,500);
  </script>
</body>
</html>
