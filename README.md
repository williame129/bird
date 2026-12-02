
<!DOCTYPE html>
<html lang="zh-TW">
<head>
<meta charset="UTF-8">
<meta name="viewport" content="width=device-width, initial-scale=1.0">
<title>Floppy Bird 2.0</title>
<style>
* { box-sizing:border-box; }
body {
  margin:0;
  min-height:100vh;
  background:linear-gradient(#b8edff,#f4fbff,#d7f5d9);
  font-family:Arial,sans-serif;
  color:#183044;
  display:flex;
  justify-content:center;
  align-items:center;
  padding:15px;
}
main { width:min(100%,500px);text-align:center; }
.stats {
  display:flex;justify-content:space-around;
  font-weight:bold;margin:12px 0;
}
canvas {
  width:100%;height:auto;display:block;
  border:5px solid white;border-radius:15px;
  touch-action:manipulation;
}
button,select {
  border:0;border-radius:10px;padding:11px 15px;
  margin:4px;font-weight:bold;cursor:pointer;
}
button {background:#f2b544;color:#382a10;}
.secondary,select {background:#e5f0f5;color:#234052;}
</style>
</head>
<body>
<main>
<h1>🐤 Floppy Bird 2.0</h1>

<div class="stats">
<span>分數：<b id="score">0</b></span>
<span>最高：<b id="best">0</b></span>
<span>速度：<b id="speed">1.0x</b></span>
</div>

<canvas id="game" width="480" height="600"></canvas>

<div>
<button id="start">開始遊戲</button>
<button id="pause" class="secondary">暫停</button>
<button id="restart" class="secondary">重新開始</button>
</div>

<div>
<select id="theme">
<option value="day">晴天</option>
<option value="night">夜晚</option>
<option value="candy">糖果世界</option>
</select>
<button id="sound" class="secondary">音效：開</button>
</div>

<p>點擊畫面或按 SPACE / ↑ 飛行</p>
<p>每 5 分速度提升！收集藍色星星取得護盾。</p>

<script>
const canvas=document.getElementById("game");
const ctx=canvas.getContext("2d");
const W=480,H=600,FLOOR=535;

const $=id=>document.getElementById(id);

let bird,pipes,items,score,best=0;
let frame=0,state="ready";
let speed=1,shield=0,theme="day";
let sound=true,audio=null,last=0;

try {
 best=Number(localStorage.getItem("floppy-best"))||0;
} catch(e) {}
$("best").textContent=best;

function beep(freq=550) {
 if(!sound)return;
 try {
  audio ||= new (window.AudioContext||window.webkitAudioContext)();
  const o=audio.createOscillator();
  const g=audio.createGain();
  o.frequency.value=freq;
  g.gain.value=.04;
  o.connect(g);g.connect(audio.destination);
  o.start();
  g.gain.exponentialRampToValueAtTime(.001,audio.currentTime+.1);
  o.stop(audio.currentTime+.1);
 } catch(e){}
}

function reset() {
 bird={x:112,y:270,v:0};
 pipes=[];items=[];score=0;frame=0;
 speed=1;shield=0;
 $("score").textContent=0;
 $("speed").textContent="1.0x";
}

function start() {
 reset();
 state="playing";
 $("start").textContent="遊戲中";
 bird.v=-6;
 last=0;
}

function flap() {
 if(state==="ready"||state==="over") {
  start();
  return;
 }
 if(state==="playing") {
  bird.v=-6.5;
  beep(650);
 }
}

function difficulty() {
 speed=Math.min(2.65,1+Math.floor(score/5)*.18);
 $("speed").textContent=speed.toFixed(1)+"x";
}

function background() {
 let sky=theme==="night"?"#172d59":
 theme==="candy"?"#ffc8e6":"#8ce0ef";

 ctx.fillStyle=sky;
 ctx.fillRect(0,0,W,H);

 if(theme==="night") {
  ctx.fillStyle="white";
  for(let i=0;i<28;i++) {
   ctx.fillRect((i*83+31)%W,(i*47+25)%430,3,3);
  }
 } else {
  ctx.fillStyle="white";
  [[65,100],[260,145],[390,75]].forEach(([x,y])=>{
   ctx.beginPath();
   ctx.arc(x,y,18,0,7);
   ctx.arc(x+22,y-7,15,0,7);
   ctx.arc(x+42,y,18,0,7);
   ctx.fill();
  });
 }

 ctx.fillStyle=theme==="night"?"#304b54":
 theme==="candy"?"#f7a8c9":"#b6e7a0";

 ctx.beginPath();
 ctx.moveTo(0,470);
 ctx.quadraticCurveTo(110,390,235,465);
 ctx.quadraticCurveTo(360,390,480,460);
 ctx.lineTo(480,FLOOR);
 ctx.lineTo(0,FLOOR);
 ctx.fill();

 ctx.fillStyle="#e9d38b";
 ctx.fillRect(0,FLOOR,W,65);
}

function drawPipe(p) {
 let b=p.y+p.gap;
 ctx.fillStyle=theme==="night"?"#6bc78b":
 theme==="candy"?"#b75cc9":"#319d50";

 ctx.fillRect(p.x,0,62,p.y-18);
 ctx.fillRect(p.x-5,p.y-20,72,20);
 ctx.fillRect(p.x,b,62,FLOOR-b+18);
 ctx.fillRect(p.x-5,b,72,20);
}

function drawBird() {
 ctx.save();
 ctx.translate(bird.x,bird.y);
 ctx.rotate(Math.max(-.5,Math.min(.65,bird.v*.065)));

 ctx.fillStyle="#ffcf43";
 ctx.beginPath();
 ctx.ellipse(0,0,20,16,0,0,7);
 ctx.fill();

 ctx.fillStyle="#f1a42c";
 ctx.beginPath();
 ctx.ellipse(-8,6,10,6,0,0,7);
 ctx.fill();

 ctx.fillStyle="white";
 ctx.beginPath();
 ctx.arc(10,-6,6,0,7);
 ctx.fill();

 ctx.fillStyle="#222";
 ctx.beginPath();
 ctx.arc(12,-6,2.5,0,7);
 ctx.fill();

 ctx.fillStyle="#f47736";
 ctx.beginPath();
 ctx.moveTo(17,0);
 ctx.lineTo(30,5);
 ctx.lineTo(17,10);
 ctx.fill();

 if(shield>0) {
  ctx.strokeStyle="#47e5ff";
  ctx.lineWidth=4;
  ctx.beginPath();
  ctx.arc(0,0,27,0,7);
  ctx.stroke();
 }
 ctx.restore();
}

function overlay(title,sub) {
 ctx.fillStyle="#102d43bb";
 ctx.fillRect(35,220,410,135);
 ctx.textAlign="center";
 ctx.fillStyle="white";
 ctx.font="bold 32px Arial";
 ctx.fillText(title,240,275);
 ctx.font="17px Arial";
 ctx.fillText(sub,240,315);
}

function end() {
 if(state!=="playing")return;
 state="over";
 $("start").textContent="再玩一次";

 if(score>best) {
  best=score;
  $("best").textContent=best;
  try {
   localStorage.setItem("floppy-best",best);
  } catch(e){}
 }
 beep(180);
}

function loop(t) {
 let dt=last?Math.min((t-last)/16.67,2):1;
 last=t;

 background();

 if(state==="playing") {
  frame+=dt;
  difficulty();

  bird.v+=.34*dt;
  bird.y+=bird.v*dt;

  if(frame>45&&frame%Math.max(55,92/speed)<dt) {
   let gap=Math.max(112,174-score*.65);
   let top=65+Math.random()*(FLOOR-gap-145);
   pipes.push({x:W+10,y:top,gap,passed:false});
  }

  if(frame%430<dt&&items.length<2) {
   items.push({
    x:W+20,
    y:110+Math.random()*300,
    taken:false
   });
  }

  for(let p of pipes) {
   p.x-=2.65*speed*dt;

   if(!p.passed&&p.x+62<bird.x) {
    p.passed=true;
    score++;
    $("score").textContent=score;
    beep(820);
   }

   if(
    bird.x+14>p.x&&bird.x-14<p.x+62&&
    (bird.y-13<p.y||bird.y+13>p.y+p.gap)
   ) {
    if(shield>0) {
     shield=0;
     p.x=-100;
     beep(300);
    } else {
     end();
    }
   }
  }

  pipes=pipes.filter(p=>p.x>-80);

  for(let it of items) {
   it.x-=2.65*speed*dt;

   ctx.fillStyle="#40d9ff";
   ctx.beginPath();
   ctx.arc(it.x,it.y,13,0,7);
   ctx.fill();

   ctx.fillStyle="#07506a";
   ctx.font="bold 17px Arial";
   ctx.textAlign="center";
   ctx.fillText("✦",it.x,it.y+6);

   if(!it.taken&&Math.hypot(
    it.x-bird.x,it.y-bird.y
   )<29) {
    it.taken=true;
    shield=1;
    beep(1000);
   }
  }

  items=items.filter(i=>i.x>-30&&!i.taken);

  if(bird.y+15>FLOOR||bird.y-15<0)end();
 }

 pipes.forEach(drawPipe);
 drawBird();

 if(state==="ready")
  overlay("FLOPPY BIRD","點擊開始！");

 if(state==="over")
  overlay("GAME OVER","得分："+score);

 if(state==="paused")
  overlay("PAUSED","按繼續恢復遊戲");

 requestAnimationFrame(loop);
}

canvas.addEventListener("pointerdown",e=>{
 e.preventDefault();
 flap();
});

$("start").onclick=()=>{
 if(state==="playing")return;
 if(state==="paused") {
  state="playing";
  $("pause").textContent="暫停";
  last=0;
 } else start();
};

$("pause").onclick=()=>{
 if(state==="playing") {
  state="paused";
  $("pause").textContent="繼續";
 } else if(state==="paused") {
  state="playing";
  $("pause").textContent="暫停";
  last=0;
 }
};

$("restart").onclick=start;
$("theme").onchange=e=>theme=e.target.value;

$("sound").onclick=()=>{
 sound=!sound;
 $("sound").textContent="音效："+(sound?"開":"關");
 if(sound)beep();
};

window.addEventListener("keydown",e=>{
 if(e.code==="Space"||e.code==="ArrowUp") {
  e.preventDefault();
  if(!e.repeat)flap();
 }
 if(e.code==="Escape")$("pause").click();
});

reset();
requestAnimationFrame(loop);
</script>
</body>
</html>
</body>
</html>
