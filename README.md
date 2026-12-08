# JEJE-CAYANGGG

<!DOCTYPE html>
<html lang="id">
<head>
  <meta charset="UTF-8">
  <meta name="viewport" content="width=device-width, initial-scale=1.0">
  <title>For You ♡</title>

  <link href="https://fonts.googleapis.com/css2?family=DM+Serif+Display&family=Poppins:wght@300;400;500;600&display=swap" rel="stylesheet">

  <style>
    * {
      margin: 0;
      padding: 0;
      box-sizing: border-box;
    }

    body {
      background: #fff0f4;
      color: #743e50;
      font-family: 'Poppins', sans-serif;
      overflow-x: hidden;
    }

    .hero {
      min-height: 100vh;
      display: flex;
      flex-direction: column;
      justify-content: center;
      align-items: center;
      text-align: center;
      padding: 30px 20px;
      background: linear-gradient(135deg, #fff0f4, #ffd6e2, #ffe9ef);
      position: relative;
    }

    .small {
      letter-spacing: 5px;
      font-size: 11px;
      color: #bb718a;
      margin-bottom: 20px;
    }

    h1 {
      font-family: 'DM Serif Display', serif;
      font-size: clamp(42px, 9vw, 76px);
      font-weight: normal;
      color: #a94e70;
      line-height: 1.15;
    }

    .subtitle {
      margin-top: 22px;
      max-width: 450px;
      line-height: 1.9;
      font-size: 14px;
      color: #87596b;
    }

    .heart {
      font-size: 40px;
      margin: 25px 0;
      animation: beat 1.2s infinite;
    }

    @keyframes beat {
      50% { transform: scale(1.2); }
    }

    .button {
      border: none;
      background: #c76d8e;
      color: white;
      padding: 14px 30px;
      border-radius: 30px;
      font-family: inherit;
      cursor: pointer;
      font-size: 13px;
      transition: .3s;
      margin-top: 25px;
      box-shadow: 0 5px 20px #d99aaf66;
    }

    .button:hover {
      background: #a94e70;
      transform: translateY(-3px);
    }

    section {
      padding: 90px 20px;
      text-align: center;
    }

    .section-title {
      font-family: 'DM Serif Display', serif;
      font-size: 38px;
      color: #a94e70;
      margin-bottom: 20px;
    }

    .letter {
      background: #fffafd;
      max-width: 650px;
      padding: 35px;
      margin: 30px auto;
      border-radius: 20px;
      box-shadow: 0 10px 35px #d99aaf33;
      line-height: 2;
      font-size: 14px;
      text-align: left;
    }

    .hidden {
      display: none;
    }

    .surprise {
      background: #ffe1e9;
    }

    .surprise p {
      max-width: 500px;
      margin: auto;
      line-height: 2;
      font-size: 14px;
    }

    footer {
      text-align: center;
      padding: 30px;
      font-size: 12px;
      color: #a56a7e;
      background: #fff0f4;
    }

    .floating-heart {
      position: fixed;
      bottom: -30px;
      color: #e58eaa;
      pointer-events: none;
      animation: floatUp 6s linear forwards;
      z-index: 10;
    }

    @keyframes floatUp {
      to {
        transform: translateY(-110vh) rotate(360deg);
        opacity: 0;
      }
    }

    html {
      scroll-behavior: smooth;
    }
  </style>
</head>

<body>

  <div class="hero">
    <p class="small">A LITTLE WEBSITE MADE WITH LOVE</p>

    <h1>For the girl<br>who makes my<br>world brighter.</h1>

    <div class="heart">♡</div>

    <p class="subtitle">
      In a world full of people, somehow my favorite
      person is still you. This little corner of the
      internet is made especially for you.
    </p>

    <button class="button" onclick="document.getElementById('letter').scrollIntoView()">
      Open My Letter ♡
    </button>
  </div>

  <section id="letter">
    <p class="small">A LETTER FOR YOU</p>
    <h2 class="section-title">Dear Someone Special,</h2>

    <div class="letter">
      <p>
        Hello, my favorite person. ♡
      </p>
      <br>
      <p>
        I don't know how to put every feeling into words,
        but I hope this little website can show you
        how special you are to me.
      </p>
      <br>
      <p>
        Thank you for being part of my days, for every
        little conversation, every laugh, and every
        beautiful memory we create together.
      </p>
      <br>
      <p>
        I hope you always find reasons to smile.
        Never forget that you deserve happiness,
        kindness, and all the beautiful things in life.
      </p>
      <br>
      <p>
        With love, ♡
      </p>
      <p><strong>Your Favorite Person.</strong></p>
    </div>
  </section>

  <section class="surprise">
    <p class="small">ONE MORE THING</p>
    <h2 class="section-title">A Little Surprise ♡</h2>

    <p>
      There is something I want you to remember:
      you make ordinary days feel extraordinary.
      And no matter how busy life gets,
      I hope you never forget how wonderful you are.
    </p>

    <button class="button" onclick="showSurprise()">
      Click for a Surprise 💗
    </button>

    <h2 id="surpriseText" class="hidden"
        style="font-family:'DM Serif Display'; margin-top:35px; color:#a94e70;">
      You are my favorite notification. ♡
    </h2>
  </section>

  <footer>
    Made with ♡, just for you.
    <br>
    © 2026 — A little piece of my heart.
  </footer>

  <script>
    function showSurprise() {
      document.getElementById('surpriseText')
        .classList.remove('hidden');

      for (let i = 0; i < 15; i++) {
        setTimeout(createHeart, i * 120);
      }
    }

    function createHeart() {
      const heart = document.createElement('div');
      heart.className = 'floating-heart';
      heart.innerHTML = '♡';

      heart.style.left = Math.random() * 100 + 'vw';
      heart.style.fontSize = (15 + Math.random() * 25) + 'px';

      document.body.appendChild(heart);

      setTimeout(() => heart.remove(), 6000);
    }

    setInterval(createHeart, 1200);
  </script>

</body>
</html>
