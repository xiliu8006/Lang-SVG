<script setup>
import { computed, ref, watch } from 'vue'

const base = import.meta.env.BASE_URL

// ADE20K-Part234 validation photos and Lang-SVG vectorizations (public/slider/). w / h: SVG canvas size.
// flat / g2304 / f4608 / g4608: [paths, PSNR] of flat2304/, gradient2304/, flat4608/, gradient4608/.
const cases = [
  { id: '00000648', w: 256, h: 256, flat: [341, 30.30], g2304: [250, 30.43], f4608: [687, 31.93], g4608: [517, 32.07] },
  { id: '00001127', w: 681, h: 512, flat: [317, 30.44], g2304: [220, 30.43], f4608: [668, 31.40], g4608: [453, 32.10] },
  { id: '00001574', w: 640, h: 480, flat: [299, 31.31], g2304: [168, 31.85], f4608: [631, 32.96], g4608: [423, 33.82] },
  { id: '00000084', w: 683, h: 512, flat: [331, 32.33], g2304: [225, 33.26] },
  { id: '00000077', w: 400, h: 600, flat: [329, 31.93], g2304: [214, 31.99], f4608: [677, 32.74], g4608: [470, 33.49] },
  { id: '00001102', w: 512, h: 683, g2304: [248, 34.14] },
  { id: '00000482', w: 256, h: 256, flat: [355, 28.42], g2304: [273, 28.56], f4608: [725, 30.05], g4608: [533, 30.09] },
  { id: '00001486', w: 640, h: 480, flat: [330, 31.48], g2304: [241, 32.67], f4608: [678, 32.78], g4608: [505, 33.81] },
  { id: '00000470', w: 683, h: 512, flat: [311, 31.06], g2304: [216, 31.23], f4608: [604, 32.56], g4608: [472, 33.13] },
  { id: '00000487', w: 576, h: 432, flat: [320, 29.11], g2304: [233, 29.30], f4608: [658, 30.70], g4608: [479, 31.16] },
  { id: '00000884', w: 256, h: 256, flat: [363, 27.47], g2304: [279, 27.68], f4608: [733, 29.17], g4608: [562, 29.14] },
]

const photoSide = { label: 'Input photo', src: (c) => `${base}slider/${c.id}.jpg` }
const modes = [
  {
    key: 'flat', button: 'Photo vs. flat fills', budget: 2304,
    left: { label: 'Lang-SVG (ours)', name: 'flat fills', stat: 'flat', src: (c) => `${base}slider/flat2304/${c.id}.svg` },
    right: photoSide,
    intro: 'Drag the divider to compare an input photo (right) with its Lang-SVG vectorization (left), a 2304-point SVG of about 330 tagged paths. The SVG side stays sharp at any zoom.',
  },
  {
    key: 'grad', button: 'Photo vs. gradients', budget: 2304,
    left: { label: 'Lang-SVG + gradients', name: 'linear gradients', stat: 'g2304', src: (c) => `${base}slider/gradient2304/${c.id}.svg` },
    right: photoSide,
    intro: 'Drag the divider to compare an input photo (right) with its Lang-SVG vectorization with linear gradients (left), a 2304-point SVG.',
  },
  {
    key: 'flatgrad', button: 'Flat vs. gradients', budget: 4608,
    left: { label: 'Gradients', name: 'gradients', stat: 'g4608', src: (c) => `${base}slider/gradient4608/${c.id}.svg` },
    right: { label: 'Flat fills', name: 'flat', stat: 'f4608', src: (c) => `${base}slider/flat4608/${c.id}.svg` },
    intro: 'Drag the divider to compare Lang-SVG with flat fills (right) and with linear gradients (left), both 4608-point SVGs.',
  },
]

const modeIdx = ref(0)
const mode = computed(() => modes[modeIdx.value])
const shown = computed(() => cases.filter((c) => [mode.value.left.stat, mode.value.right.stat].every((k) => !k || c[k])))

const idx = ref(0)
const pos = ref(50) // divider position, % from the left
const dragging = ref(false)
const stage = ref(null)

const cur = computed(() => shown.value[idx.value] || shown.value[0])
const photo = (c) => `${base}slider/${c.id}.jpg`

// Fit the stage into 960 x 620 px while keeping the image's aspect ratio.
const stageStyle = computed(() => {
  const a = cur.value.w / cur.value.h
  return { aspectRatio: `${cur.value.w} / ${cur.value.h}`, width: `min(100%, 960px, ${Math.round(620 * a)}px)` }
})

watch(idx, () => { pos.value = 50 })
const setMode = (i) => {
  const id = cur.value.id
  modeIdx.value = i
  idx.value = Math.max(0, shown.value.findIndex((c) => c.id === id))
  pos.value = 50
}
const stat = (side) => cur.value[side.stat]
// both sides are SVGs: paths / PSNR under the tag
const tagStat = (side) => (mode.value.right.stat ? `${stat(side)[0]} paths · ${stat(side)[1].toFixed(2)} dB` : '')

const setFromEvent = (e) => {
  const r = stage.value.getBoundingClientRect()
  pos.value = Math.min(100, Math.max(0, ((e.clientX - r.left) / r.width) * 100))
}
const down = (e) => {
  dragging.value = true
  stage.value.setPointerCapture(e.pointerId)
  setFromEvent(e)
}
const move = (e) => { if (dragging.value) setFromEvent(e) }
const up = () => { dragging.value = false }

const key = (e) => {
  const step = e.shiftKey ? 10 : 2
  if (e.key === 'ArrowLeft') pos.value = Math.max(0, pos.value - step)
  else if (e.key === 'ArrowRight') pos.value = Math.min(100, pos.value + step)
  else if (e.key === 'Home') pos.value = 0
  else if (e.key === 'End') pos.value = 100
  else return
  e.preventDefault()
}

const go = (d) => { idx.value = (idx.value + d + shown.value.length) % shown.value.length }
</script>

<template>
  <div class="slider-block">
    <div class="sub-heading"><h3>Photo vs. Lang-SVG</h3><span /></div>
    <div class="modes" role="tablist" aria-label="Comparison">
      <button
        v-for="(m, i) in modes"
        :key="m.key"
        type="button"
        role="tab"
        :aria-selected="i === modeIdx"
        :class="{ on: i === modeIdx }"
        @click="setMode(i)"
      >{{ m.button }}</button>
    </div>
    <p class="body-text intro">{{ mode.intro }}</p>

    <div class="viewer">
      <button class="nav prev" type="button" aria-label="Previous example" @click="go(-1)">‹</button>

      <div
        ref="stage"
        class="stage"
        :class="{ dragging }"
        :style="stageStyle"
        @pointerdown="down"
        @pointermove="move"
        @pointerup="up"
        @pointercancel="up"
      >
        <img class="layer" :src="mode.right.src(cur)" :alt="`${mode.right.label}, ADE20K ${cur.id}`" draggable="false" />
        <img
          class="layer"
          :src="mode.left.src(cur)"
          :alt="`${mode.left.label}, ADE20K ${cur.id}`"
          draggable="false"
          :style="{ clipPath: `inset(0 ${100 - pos}% 0 0)` }"
        />
        <span class="tag left" :style="{ opacity: pos > 12 ? 1 : 0 }">{{ mode.left.label }}<small v-if="tagStat(mode.left)">{{ tagStat(mode.left) }}</small></span>
        <span class="tag right" :style="{ opacity: pos < 88 ? 1 : 0 }">{{ mode.right.label }}<small v-if="tagStat(mode.right)">{{ tagStat(mode.right) }}</small></span>
        <div class="divider" :style="{ left: `${pos}%` }">
          <div
            class="knob"
            role="slider"
            tabindex="0"
            :aria-label="`Divider between ${mode.left.label} and ${mode.right.label}`"
            aria-valuemin="0"
            aria-valuemax="100"
            :aria-valuenow="Math.round(pos)"
            @keydown="key"
          >
            <span aria-hidden="true">‹ ›</span>
          </div>
        </div>
      </div>

      <button class="nav next" type="button" aria-label="Next example" @click="go(1)">›</button>
    </div>

    <div class="meta">
      ADE_val_{{ cur.id }} · {{ mode.budget }} control points ·
      <template v-if="mode.right.stat">
        {{ mode.left.name }} {{ stat(mode.left)[0] }} paths, PSNR {{ stat(mode.left)[1].toFixed(2) }} dB ·
        {{ mode.right.name }} {{ stat(mode.right)[0] }} paths, PSNR {{ stat(mode.right)[1].toFixed(2) }} dB
      </template>
      <template v-else>{{ stat(mode.left)[0] }} paths · PSNR {{ stat(mode.left)[1].toFixed(2) }} dB</template>
    </div>

    <div class="thumbs" role="tablist" aria-label="Examples">
      <button
        v-for="(c, i) in shown"
        :key="c.id"
        type="button"
        role="tab"
        :aria-selected="i === idx"
        :class="{ on: i === idx }"
        @click="idx = i"
      >
        <img :src="photo(c)" :alt="`Example ${i + 1}`" loading="lazy" />
      </button>
    </div>
  </div>
</template>

<style scoped>
.intro {
  margin: 0 0 20px;
}

.modes {
  display: flex;
  flex-wrap: wrap;
  gap: 8px;
  margin: 0 0 14px;
}

.modes button {
  padding: 7px 16px;
  border: 1.5px solid #cfccc6;
  border-radius: 999px;
  background: #fff;
  color: var(--ink);
  font: 600 14px var(--font);
  cursor: pointer;
  transition: background 0.15s ease, color 0.15s ease, border-color 0.15s ease;
}

.modes button:hover { border-color: var(--ink); }

.modes button.on {
  background: var(--ink);
  border-color: var(--ink);
  color: #fff;
}

.viewer {
  display: flex;
  align-items: center;
  justify-content: center;
  gap: 12px;
}

.stage {
  position: relative;
  overflow: hidden;
  border-radius: 14px;
  border: 1px solid var(--line);
  background: #eceae6;
  min-width: 0;
  cursor: ew-resize;
  touch-action: pan-y;
  user-select: none;
  box-shadow: 0 10px 30px rgba(0, 0, 0, 0.08);
}

.layer {
  position: absolute;
  inset: 0;
  width: 100%;
  height: 100%;
  object-fit: fill;
  pointer-events: none;
}

.tag {
  position: absolute;
  top: 12px;
  padding: 4px 10px;
  border-radius: 999px;
  background: rgba(20, 22, 24, 0.68);
  color: #fff;
  font-size: 13px;
  font-weight: 600;
  pointer-events: none;
  transition: opacity 0.15s ease;
}

.tag small {
  display: block;
  font-size: 11.5px;
  font-weight: 500;
  opacity: 0.9;
  font-variant-numeric: tabular-nums;
}

.tag.left { left: 12px; }
.tag.right { right: 12px; }

.divider {
  position: absolute;
  top: 0;
  bottom: 0;
  width: 3px;
  margin-left: -1.5px;
  background: #fff;
  box-shadow: 0 0 0 1px rgba(0, 0, 0, 0.18);
  pointer-events: none;
}

.knob {
  position: absolute;
  top: 50%;
  left: 50%;
  width: 42px;
  height: 42px;
  transform: translate(-50%, -50%);
  display: grid;
  place-items: center;
  border-radius: 50%;
  background: #fff;
  color: var(--ink);
  font-size: 18px;
  font-weight: 700;
  letter-spacing: -0.05em;
  box-shadow: 0 2px 10px rgba(0, 0, 0, 0.25);
  pointer-events: auto;
  cursor: ew-resize;
  transition: transform 0.15s ease;
}

.knob:focus-visible {
  outline: 3px solid var(--accent);
  outline-offset: 2px;
}

.stage.dragging .knob {
  transform: translate(-50%, -50%) scale(1.1);
}

.nav {
  flex: none;
  width: 40px;
  height: 40px;
  border: 1.5px solid #cfccc6;
  border-radius: 50%;
  background: #fff;
  color: var(--ink);
  font-size: 22px;
  line-height: 1;
  cursor: pointer;
}

.nav:hover {
  background: var(--ink);
  border-color: var(--ink);
  color: #fff;
}

.meta {
  margin-top: 10px;
  text-align: center;
  color: var(--muted);
  font-size: 13.5px;
  font-variant-numeric: tabular-nums;
}

.thumbs {
  margin-top: 16px;
  display: flex;
  justify-content: center;
  flex-wrap: wrap;
  gap: 8px;
}

.thumbs button {
  width: 76px;
  height: 56px;
  padding: 0;
  border: 2px solid transparent;
  border-radius: 8px;
  overflow: hidden;
  background: none;
  cursor: pointer;
  opacity: 0.6;
  transition: opacity 0.15s ease, border-color 0.15s ease;
}

.thumbs button:hover { opacity: 0.9; }

.thumbs button.on {
  border-color: var(--accent);
  opacity: 1;
}

.thumbs img {
  display: block;
  width: 100%;
  height: 100%;
  object-fit: cover;
}

@media (max-width: 640px) {
  .nav { display: none; }
  .thumbs button { width: 58px; height: 44px; }
}
</style>
