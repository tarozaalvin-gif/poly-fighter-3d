<!DOCTYPE html>
<html lang="en">
<head>
<meta charset="UTF-8">
<meta name="viewport" content="width=device-width, initial-scale=1.0, maximum-scale=1.0, user-scalable=no">
<title>POLY FIGHTER 3D — 2.5D Arcade</title>
<style>
  * { box-sizing: border-box; margin: 0; padding: 0; user-select: none; -webkit-user-select: none; }
  body { background: #111; color: #fff; font-family: 'Segoe UI', Arial, sans-serif; overflow: hidden; touch-action: none; }
  #game-container { position: fixed; inset: 0; }

  /* HUD */
  #hud { position: fixed; top: 0; left: 0; right: 0; padding: 12px 16px; display: none; justify-content: space-between; align-items: flex-start; pointer-events: none; z-index: 10; }
  .fighter-hud { width: 40%; max-width: 340px; }
  .fighter-name { font-size: 14px; font-weight: 900; letter-spacing: 1px; text-transform: uppercase; text-shadow: 0 2px 4px #000; margin-bottom: 4px; display: flex; justify-content: space-between; }
  .hp-bar-bg { width: 100%; height: 22px; background: rgba(0,0,0,0.7); border: 2px solid #fff; transform: skewX(-12deg); overflow: hidden; }
  .hp-bar-fill { height: 100%; width: 100%; background: linear-gradient(90deg, #facc15, #22c55e); transition: width 0.1s linear; }
  #p2-hud .hp-bar-fill { background: linear-gradient(270deg, #facc15, #22c55e); margin-left: auto; }
  .rounds { display: flex; gap: 6px; margin-top: 6px; }
  #p2-hud .rounds { justify-content: flex-end; }
  .round-dot { width: 14px; height: 14px; border-radius: 50%; border: 2px solid #fff; background: rgba(0,0,0,0.5); }
  .round-dot.won { background: #facc15; box-shadow: 0 0 8px #facc15; }

  #timer-box { background: rgba(0,0,0,0.75); border: 2px solid #facc15; padding: 4px 14px; border-radius: 6px; font-size: 28px; font-weight: 900; color: #facc15; text-shadow: 0 2px 6px #000; min-width: 64px; text-align: center; }

  /* Center Banner */
  #banner { position: fixed; inset: 0; display: none; justify-content: center; align-items: center; pointer-events: none; z-index: 15; }
  #banner-text { font-size: clamp(36px, 9vw, 84px); font-weight: 900; font-style: italic; color: #facc15; text-shadow: 0 4px 0 #b91c1c, 0 8px 20px rgba(0,0,0,0.9); letter-spacing: 3px; text-align: center; }

  /* Menus */
  .overlay { position: fixed; inset: 0; background: linear-gradient(135deg, rgba(15,23,42,0.96), rgba(30,41,59,0.96)); display: flex; flex-direction: column; justify-content: center; align-items: center; z-index: 20; padding: 16px; }
  h1 { font-size: clamp(28px, 6vw, 56px); font-weight: 900; font-style: italic; color: #facc15; text-shadow: 0 4px 0 #b91c1c; letter-spacing: 2px; margin-bottom: 6px; text-align: center; }
  .subtitle { font-size: 14px; color: #cbd5e1; margin-bottom: 18px; letter-spacing: 1px; }

  .char-grid { display: grid; grid-template-columns: repeat(4, minmax(110px, 150px)); gap: 10px; margin-bottom: 18px; width: 100%; max-width: 640px; }
  @media (max-width: 560px) { .char-grid { grid-template-columns: repeat(2, 1fr); } }
  .char-card { background: rgba(255,255,255,0.08); border: 3px solid #475569; border-radius: 10px; padding: 12px 8px; text-align: center; cursor: pointer; transition: 0.15s; }
  .char-card:hover { transform: translateY(-2px); border-color: #94a3b8; }
  .char-card.selected-p1 { border-color: #38bdf8; background: rgba(56,189,248,0.2); box-shadow: 0 0 15px rgba(56,189,248,0.5); }
  .char-swatch { width: 44px; height: 44px; border-radius: 50%; margin: 0 auto 8px; border: 3px solid #fff; }
  .char-name { font-weight: 800; font-size: 14px; margin-bottom: 4px; }
  .char-stats { font-size: 11px; color: #cbd5e1; line-height: 1.3; }

  .mode-row { display: flex; gap: 10px; margin-bottom: 18px; }
  .btn { background: #e11d48; color: #fff; border: none; padding: 12px 28px; font-size: 16px; font-weight: 900; letter-spacing: 1px; border-radius: 8px; cursor: pointer; text-transform: uppercase; box-shadow: 0 4px 0 #9f1239; }
  .btn:active { transform: translateY(2px); box-shadow: 0 2px 0 #9f1239; }
  .btn-secondary { background: #334155; box-shadow: 0 4px 0 #1e293b; }
  .btn-mode { background: #334155; box-shadow: 0 3px 0 #0f172a; padding: 8px 16px; font-size: 13px; }
  .btn-mode.active { background: #0284c7; box-shadow: 0 3px 0 #0369a1; }

  .controls-hint { margin-top: 14px; font-size: 12px; color: #94a3b8; text-align: center; line-height: 1.5; }

  /* Mobile Touch Controls */
  #touch-controls { position: fixed; bottom: 14px; left: 0; right: 0; padding: 0 16px; display: none; justify-content: space-between; align-items: flex-end; z-index: 12; pointer-events: none; }
  .touch-group { display: flex; gap: 10px; pointer-events: auto; }
  .t-btn { width: 58px; height: 58px; border-radius: 50%; background: rgba(255,255,255,0.18); border: 2px solid rgba(255,255,255,0.6); color: #fff; font-weight: 900; font-size: 13px; display: flex; justify-content: center; align-items: center; backdrop-filter: blur(4px); }
  .t-btn:active { background: rgba(250,204,21,0.6); transform: scale(0.92); }
  .t-btn.punch { background: rgba(239,68,68,0.45); }
  .t-btn.kick { background: rgba(245,158,11,0.45); }
  .t-btn.guard { background: rgba(56,189,248,0.45); }
</style>
</head>
<body>

<div id="game-container"></div>

<!-- HUD -->
<div id="hud">
  <div class="fighter-hud" id="p1-hud">
    <div class="fighter-name"><span id="p1-name">P1</span><span id="p1-hp-text">100</span></div>
    <div class="hp-bar-bg"><div class="hp-bar-fill" id="p1-hp"></div></div>
    <div class="rounds"><div class="round-dot" id="p1-r1"></div><div class="round-dot" id="p1-r2"></div></div>
  </div>
  <div id="timer-box">60</div>
  <div class="fighter-hud" id="p2-hud">
    <div class="fighter-name"><span id="p2-hp-text">100</span><span id="p2-name">CPU</span></div>
    <div class="hp-bar-bg"><div class="hp-bar-fill" id="p2-hp"></div></div>
    <div class="rounds"><div class="round-dot" id="p2-r1"></div><div class="round-dot" id="p2-r2"></div></div>
  </div>
</div>

<!-- Center Banner -->
<div id="banner"><div id="banner-text">FIGHT!</div></div>

<!-- Touch Controls -->
<div id="touch-controls">
  <div class="touch-group">
    <div class="t-btn" id="btn-left">◀</div>
    <div class="t-btn" id="btn-right">▶</div>
    <div class="t-btn" id="btn-jump">▲</div>
  </div>
  <div class="touch-group">
    <div class="t-btn guard" id="btn-guard">G</div>
    <div class="t-btn punch" id="btn-punch">P</div>
    <div class="t-btn kick" id="btn-kick">K</div>
  </div>
</div>

<!-- Character Select -->
<div class="overlay" id="select-screen">
  <h1>POLY FIGHTER 3D</h1>
  <div class="subtitle">CLASSIC 2.5D LOW-POLY ARCADE — CHOOSE YOUR FIGHTER</div>

  <div class="mode-row">
    <button class="btn btn-mode active" id="mode-cpu">VS CPU</button>
    <button class="btn btn-mode" id="mode-pvp">2P LOCAL</button>
  </div>

  <div class="char-grid" id="char-grid"></div>

  <button class="btn" id="start-btn">FIGHT!</button>
  <div class="controls-hint">
    <b>P1:</b> A/D Move · W Jump · S Guard · F Punch · G Kick<br>
    <b>P2:</b> ◀/▶ Move · ▲ Jump · ▼ Guard · J Punch · K Kick<br>
    Push opponent off the platform for a <b>RING OUT!</b>
  </div>
</div>

<!-- Game Over -->
<div class="overlay" id="result-screen" style="display:none;">
  <h1 id="winner-title">YOU WIN!</h1>
  <div class="subtitle" id="winner-sub">K.O.</div>
  <div style="display:flex; gap:12px;">
    <button class="btn" id="rematch-btn">REMATCH</button>
    <button class="btn btn-secondary" id="menu-btn">CHARACTER SELECT</button>
  </div>
</div>

<script src="https://cdnjs.cloudflare.com/ajax/libs/three.js/r128/three.min.js"></script>
<script>
const ROSTER = [
  { id: 'officer', name: 'OFFICER', color: 0x2563eb, accent: 0x0f172a, skin: 0xf1c27d, speed: 6.2, power: 1.0, hp: 100, desc: 'SPD: High · PWR: Balanced' },
  { id: 'brawler', name: 'BRAWLER', color: 0xdc2626, accent: 0x1e293b, skin: 0xc68642, speed: 5.5, power: 1.2, hp: 110, desc: 'SPD: Med · PWR: Heavy' },
  { id: 'martial', name: 'STRIKER', color: 0xf8fafc, accent: 0xe11d48, skin: 0xf5cfa0, speed: 7.2, power: 0.9, hp: 95,  desc: 'SPD: Very Fast · PWR: Agile' },
  { id: 'guard',   name: 'ENFORCER', color: 0x15803d, accent: 0x14532d, skin: 0x8d5524, speed: 4.8, power: 1.35, hp: 120, desc: 'SPD: Slow · PWR: Tank' }
];

let selectedCharIdx = 0;
let vsCPU = true;

// Build character select cards
const charGrid = document.getElementById('char-grid');
ROSTER.forEach((c, idx) => {
  const card = document.createElement('div');
  card.className = 'char-card' + (idx === 0 ? ' selected-p1' : '');
  card.innerHTML = `
    <div class="char-swatch" style="background:#${c.color.toString(16).padStart(6,'0')}"></div>
    <div class="char-name">${c.name}</div>
    <div class="char-stats">${c.desc}</div>
  `;
  card.onclick = () => {
    document.querySelectorAll('.char-card').forEach(el => el.classList.remove('selected-p1'));
    card.classList.add('selected-p1');
    selectedCharIdx = idx;
  };
  charGrid.appendChild(card);
});

document.getElementById('mode-cpu').onclick = () => {
  vsCPU = true;
  document.getElementById('mode-cpu').classList.add('active');
  document.getElementById('mode-pvp').classList.remove('active');
};
document.getElementById('mode-pvp').onclick = () => {
  vsCPU = false;
  document.getElementById('mode-pvp').classList.add('active');
  document.getElementById('mode-cpu').classList.remove('active');
};

// THREE.JS SCENE SETUP
const scene = new THREE.Scene();
scene.background = new THREE.Color(0x0f172a);
scene.fog = new THREE.Fog(0x0f172a, 18, 45);

const camera = new THREE.PerspectiveCamera(45, window.innerWidth / window.innerHeight, 0.1, 100);
camera.position.set(0, 3.2, 11);

const renderer = new THREE.WebGLRenderer({ antialias: true });
renderer.setSize(window.innerWidth, window.innerHeight);
renderer.setPixelRatio(Math.min(window.devicePixelRatio, 2));
renderer.shadowMap.enabled = true;
document.getElementById('game-container').appendChild(renderer.domElement);

// Lights
const hemiLight = new THREE.HemisphereLight(0xffffff, 0x334155, 0.85);
scene.add(hemiLight);

const dirLight = new THREE.DirectionalLight(0xfffbeb, 1.1);
dirLight.position.set(6, 12, 8);
dirLight.castShadow = true;
scene.add(dirLight);

// Low-Poly Arena (Ring Out enabled)
const RING_HALF = 6.5;
const ringGeo = new THREE.BoxGeometry(RING_HALF * 2, 0.6, 5.5);
const ringMat = new THREE.MeshLambertMaterial({ color: 0x334155, flatShading: true });
const ring = new THREE.Mesh(ringGeo, ringMat);
ring.position.y = -0.3;
ring.receiveShadow = true;
scene.add(ring);

// Ring Edge Warning Lines
const edgeGeo = new THREE.BoxGeometry(0.4, 0.62, 5.52);
const edgeMat = new THREE.MeshLambertMaterial({ color: 0xfacc15, flatShading: true });
const leftEdge = new THREE.Mesh(edgeGeo, edgeMat);
leftEdge.position.set(-RING_HALF + 0.2, -0.3, 0);
const rightEdge = new THREE.Mesh(edgeGeo, edgeMat);
rightEdge.position.set(RING_HALF - 0.2, -0.3, 0);
scene.add(leftEdge, rightEdge);

// Background skyline pillars for retro VF feel
for (let i = -8; i <= 8; i++) {
  const h = 4 + Math.abs(Math.sin(i * 1.7)) * 9;
  const b = new THREE.Mesh(
    new THREE.BoxGeometry(2.2, h, 2.2),
    new THREE.MeshLambertMaterial({ color: 0x1e293b, flatShading: true })
  );
  b.position.set(i * 3.1, h / 2 - 4, -10 - (i % 2) * 3);
  scene.add(b);
}

// Hit Spark Pool
const sparks = [];
function spawnSparks(x, y, color = 0xfacc15) {
  for (let i = 0; i < 8; i++) {
    const m = new THREE.Mesh(
      new THREE.OctahedronGeometry(0.14),
      new THREE.MeshBasicMaterial({ color })
    );
    m.position.set(x, y, 0.3);
    scene.add(m);
    sparks.push({
      mesh: m,
      vx: (Math.random() - 0.5) * 9,
      vy: (Math.random() - 0.2) * 9,
      vz: (Math.random() - 0.5) * 4,
      life: 0.28
    });
  }
}

// Create Low-Poly Fighter Mesh
function createFighterMesh(data) {
  const root = new THREE.Group();
  const bodyMat = new THREE.MeshLambertMaterial({ color: data.color, flatShading: true });
  const accentMat = new THREE.MeshLambertMaterial({ color: data.accent, flatShading: true });
  const skinMat = new THREE.MeshLambertMaterial({ color: data.skin, flatShading: true });

  // Torso
  const torso = new THREE.Mesh(new THREE.BoxGeometry(0.85, 1.05, 0.55), bodyMat);
  torso.position.y = 1.55;
  torso.castShadow = true;
  root.add(torso);

  // Head
  const head = new THREE.Mesh(new THREE.BoxGeometry(0.55, 0.58, 0.55), skinMat);
  head.position.y = 2.4;
  head.castShadow = true;
  root.add(head);

  // Hair / Hat top
  const hair = new THREE.Mesh(new THREE.BoxGeometry(0.58, 0.2, 0.58), accentMat);
  hair.position.y = 2.72;
  root.add(hair);

  // Limbs with pivots
  const armGeo = new THREE.BoxGeometry(0.32, 0.9, 0.32);
  const legGeo = new THREE.BoxGeometry(0.36, 1.0, 0.36);

  const lArmPivot = new THREE.Group(); lArmPivot.position.set(0.58, 1.95, 0);
  const lArm = new THREE.Mesh(armGeo, bodyMat); lArm.position.y = -0.38; lArmPivot.add(lArm);
  root.add(lArmPivot);

  const rArmPivot = new THREE.Group(); rArmPivot.position.set(-0.58, 1.95, 0);
  const rArm = new THREE.Mesh(armGeo, bodyMat); rArm.position.y = -0.38; rArmPivot.add(rArm);
  root.add(rArmPivot);

  const lLegPivot = new THREE.Group(); lLegPivot.position.set(0.24, 1.0, 0);
  const lLeg = new THREE.Mesh(legGeo, accentMat); lLeg.position.y = -0.48; lLegPivot.add(lLeg);
  root.add(lLegPivot);

  const rLegPivot = new THREE.Group(); rLegPivot.position.set(-0.24, 1.0, 0);
  const rLeg = new THREE.Mesh(legGeo, accentMat); rLeg.position.y = -0.48; rLegPivot.add(rLeg);
  root.add(rLegPivot);

  return { root, torso, lArmPivot, rArmPivot, lLegPivot, rLegPivot };
}

// Game State
let p1, p2;
let p1Wins = 0, p2Wins = 0;
let roundTimer = 60;
let state = 'MENU'; // MENU, INTRO, FIGHT, ROUND_END, MATCH_END
let shakeTime = 0;
let bannerTimer = 0;
let cpuCooldown = 0;

function makeFighter(data, x, facing) {
  const rig = createFighterMesh(data);
  rig.root.position.set(x, 0, 0);
  rig.root.rotation.y = facing === 1 ? Math.PI / 2 : -Math.PI / 2;
  scene.add(rig.root);
  return {
    data, rig,
    x, y: 0, vx: 0, vy: 0,
    facing,
    hp: data.hp, maxHp: data.hp,
    action: 'idle', // idle, walk, guard, punch, kick, hit, ko
    actionTimer: 0,
    hitRegistered: false,
    grounded: true
  };
}

function showBanner(text, duration = 1.2) {
  const b = document.getElementById('banner');
  document.getElementById('banner-text').innerText = text;
  b.style.display = 'flex';
  bannerTimer = duration;
}

function startMatch() {
  document.getElementById('select-screen').style.display = 'none';
  document.getElementById('result-screen').style.display = 'none';
  document.getElementById('hud').style.display = 'flex';
  document.getElementById('touch-controls').style.display = 'flex';
  p1Wins = 0; p2Wins = 0;
  updateRoundDots();
  resetRound();
}

function resetRound() {
  if (p1) scene.remove(p1.rig.root);
  if (p2) scene.remove(p2.rig.root);

  const d1 = ROSTER[selectedCharIdx];
  const d2 = ROSTER[(selectedCharIdx + 1) % ROSTER.length];

  p1 = makeFighter(d1, -3.2, 1);
  p2 = makeFighter(d2, 3.2, -1);

  document.getElementById('p1-name').innerText = d1.name;
  document.getElementById('p2-name').innerText = vsCPU ? 'CPU ' + d2.name : d2.name;

  roundTimer = 60;
  state = 'INTRO';
  showBanner('ROUND ' + (p1Wins + p2Wins + 1), 1.0);
  setTimeout(() => {
    if (state === 'INTRO') {
      state = 'FIGHT';
      showBanner('FIGHT!', 0.7);
    }
  }, 1050);
  updateHUD();
}

function updateRoundDots() {
  document.getElementById('p1-r1').classList.toggle('won', p1Wins >= 1);
  document.getElementById('p1-r2').classList.toggle('won', p1Wins >= 2);
  document.getElementById('p2-r1').classList.toggle('won', p2Wins >= 1);
  document.getElementById('p2-r2').classList.toggle('won', p2Wins >= 2);
}

function updateHUD() {
  if (!p1 || !p2) return;
  const p1Pct = Math.max(0, (p1.hp / p1.maxHp) * 100);
  const p2Pct = Math.max(0, (p2.hp / p2.maxHp) * 100);
  document.getElementById('p1-hp').style.width = p1Pct + '%';
  document.getElementById('p2-hp').style.width = p2Pct + '%';
  document.getElementById('p1-hp-text').innerText = Math.ceil(Math.max(0, p1.hp));
  document.getElementById('p2-hp-text').innerText = Math.ceil(Math.max(0, p2.hp));
  document.getElementById('timer-box').innerText = Math.ceil(Math.max(0, roundTimer));
}

// Inputs
const keys = {};
window.addEventListener('keydown', e => { keys[e.code] = true; });
window.addEventListener('keyup', e => { keys[e.code] = false; });

const touch = { left: false, right: false, jump: false, guard: false, punch: false, kick: false };
function bindTouch(id, prop) {
  const el = document.getElementById(id);
  el.addEventListener('touchstart', e => { e.preventDefault(); touch[prop] = true; });
  el.addEventListener('touchend', e => { e.preventDefault(); touch[prop] = false; });
  el.addEventListener('mousedown', () => { touch[prop] = true; });
  el.addEventListener('mouseup', () => { touch[prop] = false; });
}
bindTouch('btn-left', 'left');
bindTouch('btn-right', 'right');
bindTouch('btn-jump', 'jump');
bindTouch('btn-guard', 'guard');
bindTouch('btn-punch', 'punch');
bindTouch('btn-kick', 'kick');

function endRound(winnerNum, reason) {
  if (state !== 'FIGHT') return;
  state = 'ROUND_END';
  if (winnerNum === 1) p1Wins++;
  else if (winnerNum === 2) p2Wins++;
  updateRoundDots();
  showBanner(reason, 1.8);

  setTimeout(() => {
    if (p1Wins >= 2 || p2Wins >= 2) {
      state = 'MATCH_END';
      document.getElementById('winner-title').innerText = p1Wins >= 2 ? 'PLAYER 1 WINS!' : (vsCPU ? 'CPU WINS!' : 'PLAYER 2 WINS!');
      document.getElementById('winner-sub').innerText = reason;
      document.getElementById('result-screen').style.display = 'flex';
      document.getElementById('touch-controls').style.display = 'none';
    } else {
      resetRound();
    }
  }, 1900);
}

function applyAttack(attacker, defender, type) {
  const reach = type === 'punch' ? 1.85 : 2.35;
  const dist = Math.abs(attacker.x - defender.x);
  const yDist = Math.abs(attacker.y - defender.y);
  const facingTarget = (defender.x - attacker.x) * attacker.facing >= -0.2;

  if (dist <= reach && yDist < 1.5 && facingTarget) {
    const baseDmg = (type === 'punch' ? 10 : 16) * attacker.data.power;
    const isGuarding = defender.action === 'guard' && defender.grounded;
    const dmg = isGuarding ? baseDmg * 0.15 : baseDmg;
    defender.hp -= dmg;
    defender.vx = attacker.facing * (isGuarding ? 3.5 : (type === 'kick' ? 8.5 : 5.5));
    spawnSparks((attacker.x + defender.x) / 2, defender.y + 1.6, isGuarding ? 0x38bdf8 : 0xfacc15);

    if (!isGuarding) {
      defender.action = 'hit';
      defender.actionTimer = type === 'kick' ? 0.32 : 0.22;
      shakeTime = 0.15;
    }
    attacker.hitRegistered = true;

    if (defender.hp <= 0) {
      defender.hp = 0;
      defender.action = 'ko';
      endRound(attacker === p1 ? 1 : 2, 'K.O.!');
    }
  }
}

function updateFighter(f, inp, dt) {
  if (f.action === 'ko') {
    f.rig.root.rotation.z = f.facing === 1 ? Math.PI / 2 : -Math.PI / 2;
    f.rig.root.position.y = Math.max(0.3, f.y);
    return;
  }

  // Gravity & Ring Out
  const onRing = Math.abs(f.x) <= RING_HALF + 0.15;
  if (!f.grounded || !onRing) {
    f.vy -= 22 * dt;
  }
  f.y += f.vy * dt;
  if (onRing && f.y <= 0 && f.vy <= 0) {
    f.y = 0;
    f.vy = 0;
    f.grounded = true;
  }

  // Check Ring Out
  if (f.y < -3.5 && state === 'FIGHT') {
    endRound(f === p1 ? 2 : 1, 'RING OUT!');
  }

  // Timers
  if (f.actionTimer > 0) {
    f.actionTimer -= dt;
    if (f.actionTimer <= 0 && (f.action === 'punch' || f.action === 'kick' || f.action === 'hit')) {
      f.action = 'idle';
    }
  }

  // Controls
  if (state === 'FIGHT' && f.action !== 'hit' && f.action !== 'punch' && f.action !== 'kick') {
    if (inp.guard && f.grounded) {
      f.action = 'guard';
      f.vx *= 0.7;
    } else if (inp.punch) {
      f.action = 'punch';
      f.actionTimer = 0.24;
      f.hitRegistered = false;
      f.vx = f.facing * 2.5;
    } else if (inp.kick) {
      f.action = 'kick';
         f.actionTimer = 0.34;
      f.hitRegistered = false;
      f.vx = f.facing * 3.5;
    } else {
      let move = 0;
      if (inp.left) move -= 1;
      if (inp.right) move += 1;
      f.vx = move * f.data.speed;
      f.action = move !== 0 ? 'walk' : 'idle';
      if (inp.jump && f.grounded) {
        f.vy = 9.5;
        f.grounded = false;
      }
    }
  } else {
    f.vx *= 0.88;
  }

  f.x += f.vx * dt;

  // Hit detection window
  if ((f.action === 'punch' || f.action === 'kick') && !f.hitRegistered && f.actionTimer < 0.16) {
    applyAttack(f, f === p1 ? p2 : p1, f.action);
  }

  // Animations (Simple Low-Poly Rigging)
  const r = f.rig;
  r.root.position.set(f.x, f.y, 0);
  r.root.rotation.y = f.facing === 1 ? Math.PI / 2 : -Math.PI / 2;

  const t = performance.now() * 0.01;
  r.lArmPivot.rotation.set(0, 0, 0);
  r.rArmPivot.rotation.set(0, 0, 0);
  r.lLegPivot.rotation.set(0, 0, 0);
  r.rLegPivot.rotation.set(0, 0, 0);

  if (f.action === 'walk') {
    r.lLegPivot.rotation.x = Math.sin(t * 1.4) * 0.6;
    r.rLegPivot.rotation.x = -Math.sin(t * 1.4) * 0.6;
    r.lArmPivot.rotation.x = -Math.sin(t * 1.4) * 0.45;
    r.rArmPivot.rotation.x = Math.sin(t * 1.4) * 0.45;
  } else if (f.action === 'punch') {
    r.lArmPivot.rotation.x = -Math.PI / 2;
    r.rArmPivot.rotation.x = 0.4;
  } else if (f.action === 'kick') {
    r.lLegPivot.rotation.x = -Math.PI / 2.1;
    r.rArmPivot.rotation.x = 0.6;
  } else if (f.action === 'guard') {
    r.lArmPivot.rotation.x = -1.2;
    r.rArmPivot.rotation.x = -1.2;
  } else if (f.action === 'hit') {
    r.torso.rotation.x = -0.25;
  } else {
    r.torso.rotation.x = 0;
  }
}

function getCPUInput(dt) {
  cpuCooldown -= dt;
  const dist = p1.x - p2.x;
  const absDist = Math.abs(dist);
  const inp = { left: false, right: false, jump: false, guard: false, punch: false, kick: false };

  if (absDist > 2.0) {
    if (dist < 0) inp.left = true;
    else inp.right = true;
  } else if (cpuCooldown <= 0) {
    const r = Math.random();
    if (r < 0.42) inp.punch = true;
    else if (r < 0.75) inp.kick = true;
    else if (r < 0.9) inp.guard = true;
    else inp.jump = true;
    cpuCooldown = 0.35 + Math.random() * 0.35;
  }
  return inp;
}

// Main Loop
let lastTime = performance.now();
function animate(now) {
  requestAnimationFrame(animate);
  const dt = Math.min((now - lastTime) / 1000, 0.05);
  lastTime = now;

  if (bannerTimer > 0) {
    bannerTimer -= dt;
    if (bannerTimer <= 0) document.getElementById('banner').style.display = 'none';
  }

  if (p1 && p2 && (state === 'FIGHT' || state === 'INTRO' || state === 'ROUND_END')) {
    // Auto-face each other
    if (p1.x < p2.x) { p1.facing = 1; p2.facing = -1; }
    else { p1.facing = -1; p2.facing = 1; }

    // Prevent overlap
    const minSep = 1.05;
    if (Math.abs(p1.x - p2.x) < minSep && Math.abs(p1.y - p2.y) < 1.2) {
      const push = (minSep - Math.abs(p1.x - p2.x)) * 0.5;
      if (p1.x < p2.x) { p1.x -= push; p2.x += push; }
      else { p1.x += push; p2.x -= push; }
    }

    const p1Inp = {
      left: keys['KeyA'] || touch.left,
      right: keys['KeyD'] || touch.right,
      jump: keys['KeyW'] || touch.jump,
      guard: keys['KeyS'] || touch.guard,
      punch: keys['KeyF'] || touch.punch,
      kick: keys['KeyG'] || touch.kick
    };

    const p2Inp = vsCPU ? getCPUInput(dt) : {
      left: keys['ArrowLeft'],
      right: keys['ArrowRight'],
      jump: keys['ArrowUp'],
      guard: keys['ArrowDown'],
      punch: keys['KeyJ'],
      kick: keys['KeyK']
    };

    if (state === 'FIGHT') {
      roundTimer -= dt;
      if (roundTimer <= 0) {
        roundTimer = 0;
        endRound(p1.hp >= p2.hp ? 1 : 2, 'TIME OVER!');
      }
    }

    updateFighter(p1, p1Inp, dt);
    updateFighter(p2, p2Inp, dt);
    updateHUD();

    // Dynamic 2.5D Camera
    const midX = (p1.x + p2.x) * 0.5;
    const spread = Math.abs(p1.x - p2.x);
    const targetZ = Math.min(13.5, Math.max(8.5, 7.2 + spread * 0.85));
    let camX = midX;
    let camY = 3.0;
    if (shakeTime > 0) {
      shakeTime -= dt;
      camX += (Math.random() - 0.5) * 0.35;
      camY += (Math.random() - 0.5) * 0.25;
    }
    camera.position.x += (camX - camera.position.x) * 0.1;
    camera.position.y += (camY - camera.position.y) * 0.1;
    camera.position.z += (targetZ - camera.position.z) * 0.1;
    camera.lookAt(midX, 1.5, 0);
  }

  // Update Sparks
  for (let i = sparks.length - 1; i >= 0; i--) {
    const s = sparks[i];
    s.life -= dt;
    s.mesh.position.x += s.vx * dt;
    s.mesh.position.y += s.vy * dt;
    s.mesh.position.z += s.vz * dt;
    s.mesh.scale.setScalar(Math.max(0.01, s.life * 3));
    if (s.life <= 0) {
      scene.remove(s.mesh);
      sparks.splice(i, 1);
    }
  }

  renderer.render(scene, camera);
}
requestAnimationFrame(animate);

window.addEventListener('resize', () => {
  camera.aspect = window.innerWidth / window.innerHeight;
  camera.updateProjectionMatrix();
  renderer.setSize(window.innerWidth, window.innerHeight);
});

document.getElementById('start-btn').onclick = startMatch;
document.getElementById('rematch-btn').onclick = startMatch;
document.getElementById('menu-btn').onclick = () => {
  document.getElementById('result-screen').style.display = 'none';
  document.getElementById('hud').style.display = 'none';
  document.getElementById('touch-controls').style.display = 'none';
  document.getElementById('select-screen').style.display = 'flex';
  state = 'MENU';
};
</script>
</body>
</html>
