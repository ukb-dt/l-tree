<!doctype html>
<html lang="en">
<head>
  <meta charset="utf-8" />
  <meta name="viewport" content="width=device-width,initial-scale=1" />
  <title>Ukb-Fractal Tree</title>
  <script src="https://cdn.tailwindcss.com"></script>
  <style>
    body { margin: 0; overflow-x: hidden; }
    .knob { 
      -webkit-appearance: none; 
      appearance: none; 
      height: 6px; 
      border-radius: 999px; 
      background: #334155;
      outline: none;
    }
    .knob::-webkit-slider-thumb { 
      -webkit-appearance: none; 
      width: 20px; 
      height: 20px; 
      border-radius: 50%; 
      background: linear-gradient(135deg, #6366f1, #8b5cf6);
      box-shadow: 0 2px 8px rgba(99,102,241,0.4);
      cursor: pointer;
    }
    .knob::-moz-range-thumb {
      width: 20px; 
      height: 20px; 
      border-radius: 50%; 
      background: linear-gradient(135deg, #6366f1, #8b5cf6);
      box-shadow: 0 2px 8px rgba(99,102,241,0.4);
      cursor: pointer;
      border: none;
    }
  </style>
</head>
<body class="bg-gradient-to-b from-slate-900 via-slate-800 to-slate-900 text-slate-100 min-h-screen">

  <main class="max-w-7xl mx-auto p-6">
    <header class="mb-8">
      <h1 class="text-3xl font-bold bg-gradient-to-r from-emerald-400 to-cyan-400 bg-clip-text text-transparent">
        UKB-Fractal Tree
      </h1>
      <p class="text-slate-400 mt-2">Interactive encoder-decoder visualization: soil → roots → trunk → branches → canopy</p>
    </header>

    <div class="grid grid-cols-1 lg:grid-cols-4 gap-6">
      <!-- Canvas -->
      <div class="lg:col-span-3">
        <div class="bg-gradient-to-b from-blue-950/30 to-green-950/20 rounded-2xl p-6 border border-slate-700 relative overflow-hidden">
          <canvas id="treeCanvas" width="1200" height="800" class="w-full h-auto"></canvas>
          
          <!-- Stats overlay -->
          <div class="absolute top-6 right-6 bg-slate-900/90 backdrop-blur rounded-lg p-4 border border-slate-700">
            <div class="text-xs space-y-2">
              <div class="flex justify-between gap-6">
                <span class="text-slate-400">Energy:</span>
                <span class="font-mono text-emerald-400" id="statEnergy">50</span>
              </div>
              <div class="flex justify-between gap-6">
                <span class="text-slate-400">Compress:</span>
                <span class="font-mono text-cyan-400" id="statCompress">50</span>
              </div>
              <div class="flex justify-between gap-6">
                <span class="text-slate-400">Divergence:</span>
                <span class="font-mono text-violet-400" id="statDiverge">50</span>
              </div>
              <div class="flex justify-between gap-6">
                <span class="text-slate-400">Complexity:</span>
                <span class="font-mono text-pink-400" id="statPerp">50</span>
              </div>
            </div>
          </div>
        </div>
      </div>

      <!-- Controls -->
      <aside class="space-y-4">
        <!-- Layer toggles -->
        <div class="bg-slate-800 rounded-xl p-4 border border-slate-700">
          <h3 class="text-sm font-semibold mb-3">Tree Layers</h3>
          <div class="space-y-2 text-xs">
            <label class="flex items-center gap-3 p-2 rounded hover:bg-slate-700 cursor-pointer">
              <input type="checkbox" id="toggleSoil" checked class="w-4 h-4 rounded accent-amber-500">
              <span>🌱 Soil (θ′)</span>
            </label>
            <label class="flex items-center gap-3 p-2 rounded hover:bg-slate-700 cursor-pointer">
              <input type="checkbox" id="toggleRoots" checked class="w-4 h-4 rounded accent-emerald-500">
              <span>🌿 Roots (θ)</span>
            </label>
            <label class="flex items-center gap-3 p-2 rounded hover:bg-slate-700 cursor-pointer">
              <input type="checkbox" id="toggleTrunk" checked class="w-4 h-4 rounded accent-cyan-500">
              <span>🪵 Trunk (Σ)</span>
            </label>
            <label class="flex items-center gap-3 p-2 rounded hover:bg-slate-700 cursor-pointer">
              <input type="checkbox" id="toggleBranches" checked class="w-4 h-4 rounded accent-violet-500">
              <span>🌳 Branches (h)</span>
            </label>
            <label class="flex items-center gap-3 p-2 rounded hover:bg-slate-700 cursor-pointer">
              <input type="checkbox" id="toggleCanopy" checked class="w-4 h-4 rounded accent-pink-500">
              <span>🍃 Canopy (ΔS)</span>
            </label>
          </div>
        </div>

        <!-- Parameter controls -->
        <div class="bg-slate-800 rounded-xl p-4 border border-slate-700">
          <h3 class="text-sm font-semibold mb-4">Parameters</h3>
          <div class="space-y-4">
            <div>
              <div class="flex justify-between text-xs mb-2">
                <span class="text-slate-300">Energy</span>
                <span class="font-mono text-emerald-400" id="valEnergy">50</span>
              </div>
              <input type="range" id="energy" min="0" max="100" value="50" class="knob w-full">
              <p class="text-[10px] text-slate-500 mt-1">Root growth & nutrient flow</p>
            </div>

            <div>
              <div class="flex justify-between text-xs mb-2">
                <span class="text-slate-300">Compression</span>
                <span class="font-mono text-cyan-400" id="valCompress">50</span>
              </div>
              <input type="range" id="compress" min="0" max="100" value="50" class="knob w-full">
              <p class="text-[10px] text-slate-500 mt-1">Trunk bottleneck width</p>
            </div>

            <div>
              <div class="flex justify-between text-xs mb-2">
                <span class="text-slate-300">Divergence</span>
                <span class="font-mono text-violet-400" id="valDiverge">50</span>
              </div>
              <input type="range" id="diverge" min="0" max="100" value="50" class="knob w-full">
              <p class="text-[10px] text-slate-500 mt-1">Branch splitting intensity</p>
            </div>

            <div>
              <div class="flex justify-between text-xs mb-2">
                <span class="text-slate-300">Complexity</span>
                <span class="font-mono text-pink-400" id="valPerp">50</span>
              </div>
              <input type="range" id="perp" min="0" max="100" value="50" class="knob w-full">
              <p class="text-[10px] text-slate-500 mt-1">Leaf density & variation</p>
            </div>
          </div>
        </div>

        <!-- Presets -->
        <div class="bg-slate-800 rounded-xl p-4 border border-slate-700">
          <h3 class="text-sm font-semibold mb-3">Presets</h3>
          <div class="grid grid-cols-1 gap-2 text-xs">
            <button id="presetBalanced" class="px-3 py-2 rounded-lg bg-gradient-to-r from-indigo-600 to-violet-600 hover:from-indigo-500 hover:to-violet-500">
              ⚖️ Balanced
            </button>
            <button id="presetEncoder" class="px-3 py-2 rounded-lg bg-gradient-to-r from-emerald-600 to-cyan-600 hover:from-emerald-500 hover:to-cyan-500">
              ⬇️ Encoder Heavy
            </button>
            <button id="presetDecoder" class="px-3 py-2 rounded-lg bg-gradient-to-r from-pink-600 to-rose-600 hover:from-pink-500 hover:to-rose-500">
              ⬆️ Decoder Heavy
            </button>
          </div>
        </div>
      </aside>
    </div>
  </main>

  <script>
    const canvas = document.getElementById('treeCanvas');
    const ctx = canvas.getContext('2d');
    
    const state = {
      energy: 50,
      compress: 50,
      diverge: 50,
      perp: 50,
      layers: {
        soil: true,
        roots: true,
        trunk: true,
        branches: true,
        canopy: true
      }
    };

    function map(value, inMin, inMax, outMin, outMax) {
      return outMin + (outMax - outMin) * ((value - inMin) / (inMax - inMin));
    }

    function drawSoil() {
      if (!state.layers.soil) return;
      
      const size = map(state.energy, 0, 100, 40, 80);
      const grd = ctx.createRadialGradient(600, 750, 0, 600, 750, size);
      grd.addColorStop(0, 'rgba(139, 92, 46, 0.8)');
      grd.addColorStop(1, 'rgba(69, 46, 23, 0.3)');
      
      ctx.fillStyle = grd;
      ctx.beginPath();
      ctx.arc(600, 750, size, 0, Math.PI * 2);
      ctx.fill();
      
      ctx.fillStyle = 'rgba(255, 255, 255, 0.6)';
      ctx.font = '14px monospace';
      ctx.textAlign = 'center';
      ctx.fillText("θ′", 600, 755);
    }

    function drawRoots() {
      if (!state.layers.roots) return;
      
      const thickness = map(state.energy, 0, 100, 2, 8);
      const spread = map(state.energy, 0, 100, 100, 200);
      
      ctx.strokeStyle = 'rgba(52, 211, 153, 0.7)';
      ctx.lineWidth = thickness;
      ctx.lineCap = 'round';
      
      // Main roots
      for (let i = 0; i < 5; i++) {
        const angle = (Math.PI / 4) * (i - 2) + Math.PI/2;
        const length = spread + Math.random() * 50;
        
        ctx.beginPath();
        ctx.moveTo(600, 750);
        const endX = 600 + Math.cos(angle) * length;
        const endY = 750 + Math.sin(angle) * length;
        ctx.quadraticCurveTo(
          600 + Math.cos(angle) * length * 0.5 + (Math.random() - 0.5) * 30,
          750 + Math.sin(angle) * length * 0.5 + (Math.random() - 0.5) * 30,
          endX, endY
        );
        ctx.stroke();
        
        // Fine roots
        ctx.lineWidth = thickness * 0.4;
        for (let j = 0; j < 2; j++) {
          const subAngle = angle + (Math.random() - 0.5) * 0.5;
          const subLength = length * 0.6;
          ctx.beginPath();
          ctx.moveTo(endX, endY);
          ctx.lineTo(
            endX + Math.cos(subAngle) * subLength,
            endY + Math.sin(subAngle) * subLength
          );
          ctx.stroke();
        }
        ctx.lineWidth = thickness;
      }
    }

    function drawTrunk() {
      if (!state.layers.trunk) return;
      
      const width = map(state.compress, 0, 100, 20, 80);
      const height = 300;
      
      const grd = ctx.createLinearGradient(600 - width/2, 750, 600 + width/2, 750);
      grd.addColorStop(0, 'rgba(92, 76, 54, 0.9)');
      grd.addColorStop(0.5, 'rgba(120, 100, 70, 0.9)');
      grd.addColorStop(1, 'rgba(92, 76, 54, 0.9)');
      
      ctx.fillStyle = grd;
      ctx.beginPath();
      ctx.moveTo(600 - width/2, 750);
      ctx.lineTo(600 - width/3, 750 - height);
      ctx.lineTo(600 + width/3, 750 - height);
      ctx.lineTo(600 + width/2, 750);
      ctx.closePath();
      ctx.fill();
      
      // Bark texture
      ctx.strokeStyle = 'rgba(0, 0, 0, 0.3)';
      ctx.lineWidth = 2;
      for (let i = 0; i < 8; i++) {
        const y = 750 - height * (i / 8);
        ctx.beginPath();
        ctx.moveTo(600 - width/2, y);
        ctx.lineTo(600 + width/2, y);
        ctx.stroke();
      }
    }

    function drawBranch(x, y, angle, length, depth, maxDepth) {
      if (depth > maxDepth || length < 5) return;
      
      const thickness = map(depth, 0, maxDepth, 8, 1);
      ctx.lineWidth = thickness;
      ctx.strokeStyle = `rgba(139, 92, 46, ${map(depth, 0, maxDepth, 0.9, 0.5)})`;
      
      const endX = x + Math.cos(angle) * length;
      const endY = y + Math.sin(angle) * length;
      
      ctx.beginPath();
      ctx.moveTo(x, y);
      ctx.lineTo(endX, endY);
      ctx.stroke();
      
      const divergence = map(state.diverge, 0, 100, 0.2, 0.8);
      const numBranches = depth === 0 ? 3 : 2;
      
      for (let i = 0; i < numBranches; i++) {
        const newAngle = angle + (Math.random() - 0.5) * divergence;
        const lengthFactor = map(state.diverge, 0, 100, 0.6, 0.8);
        drawBranch(endX, endY, newAngle, length * lengthFactor, depth + 1, maxDepth);
      }
    }

    function drawBranches() {
      if (!state.layers.branches) return;
      
      const maxDepth = Math.floor(map(state.diverge, 0, 100, 3, 7));
      const baseLength = 80;
      
      // Main branches
      drawBranch(600, 450, -Math.PI/2, baseLength, 0, maxDepth);
      drawBranch(580, 500, -Math.PI/2 - 0.4, baseLength * 0.9, 0, maxDepth - 1);
      drawBranch(620, 500, -Math.PI/2 + 0.4, baseLength * 0.9, 0, maxDepth - 1);
    }

    function drawLeaf(x, y, size, hue) {
      ctx.fillStyle = `hsla(${hue}, 70%, 50%, 0.7)`;
      ctx.beginPath();
      ctx.ellipse(x, y, size, size * 1.5, Math.random() * Math.PI, 0, Math.PI * 2);
      ctx.fill();
    }

    function drawCanopy() {
      if (!state.layers.canopy) return;
      
      const density = map(state.perp, 0, 100, 50, 300);
      const spread = map(state.compress, 100, 0, 150, 300);
      
      for (let i = 0; i < density; i++) {
        const angle = Math.random() * Math.PI * 2;
        const radius = Math.random() * spread;
        const x = 600 + Math.cos(angle) * radius;
        const y = 350 + Math.sin(angle) * radius * 0.6 - 50;
        
        const size = map(state.perp, 0, 100, 3, 8);
        const hue = 120 + Math.random() * 60;
        
        drawLeaf(x, y, size, hue);
      }
    }

    function draw() {
      ctx.clearRect(0, 0, canvas.width, canvas.height);
      
      // Sky gradient
      const skyGrad = ctx.createLinearGradient(0, 0, 0, canvas.height);
      skyGrad.addColorStop(0, '#1e293b');
      skyGrad.addColorStop(1, '#0f172a');
      ctx.fillStyle = skyGrad;
      ctx.fillRect(0, 0, canvas.width, canvas.height);
      
      drawSoil();
      drawRoots();
      drawTrunk();
      drawBranches();
      drawCanopy();
    }

    function updateStats() {
      document.getElementById('statEnergy').textContent = state.energy;
      document.getElementById('statCompress').textContent = state.compress;
      document.getElementById('statDiverge').textContent = state.diverge;
      document.getElementById('statPerp').textContent = state.perp;
      
      document.getElementById('valEnergy').textContent = state.energy;
      document.getElementById('valCompress').textContent = state.compress;
      document.getElementById('valDiverge').textContent = state.diverge;
      document.getElementById('valPerp').textContent = state.perp;
    }

    // Event listeners
    document.getElementById('energy').addEventListener('input', e => {
      state.energy = parseInt(e.target.value);
      updateStats();
      draw();
    });

    document.getElementById('compress').addEventListener('input', e => {
      state.compress = parseInt(e.target.value);
      updateStats();
      draw();
    });

    document.getElementById('diverge').addEventListener('input', e => {
      state.diverge = parseInt(e.target.value);
      updateStats();
      draw();
    });

    document.getElementById('perp').addEventListener('input', e => {
      state.perp = parseInt(e.target.value);
      updateStats();
      draw();
    });

    ['soil', 'roots', 'trunk', 'branches', 'canopy'].forEach(layer => {
      document.getElementById('toggle' + layer.charAt(0).toUpperCase() + layer.slice(1))
        .addEventListener('change', e => {
          state.layers[layer] = e.target.checked;
          draw();
        });
    });

    document.getElementById('presetBalanced').addEventListener('click', () => {
      state.energy = state.compress = state.diverge = state.perp = 50;
      document.querySelectorAll('input[type="range"]').forEach(el => el.value = 50);
      updateStats();
      draw();
    });

    document.getElementById('presetEncoder').addEventListener('click', () => {
      state.energy = 80;
      state.compress = 30;
      state.diverge = 30;
      state.perp = 20;
      document.getElementById('energy').value = 80;
      document.getElementById('compress').value = 30;
      document.getElementById('diverge').value = 30;
      document.getElementById('perp').value = 20;
      updateStats();
      draw();
    });

    document.getElementById('presetDecoder').addEventListener('click', () => {
      state.energy = 30;
      state.compress = 75;
      state.diverge = 80;
      state.perp = 85;
      document.getElementById('energy').value = 30;
      document.getElementById('compress').value = 75;
      document.getElementById('diverge').value = 80;
      document.getElementById('perp').value = 85;
      updateStats();
      draw();
    });

    // Initial draw
    updateStats();
    draw();
  </script>
</body>
</html>
