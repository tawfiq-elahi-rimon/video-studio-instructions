# Video Studio Instructions (attach this file to a Claude chat)

You are reading a self-contained instruction file. When the user attaches it together with their own files (a markdown scene plan, a voiceover .mp3, an .srt), follow everything below. It contains a fixed video design, a build workflow, the questions to ask (only when something is missing) and the after-video steps. It contains no personal logos, names or links. Any brand name or logo comes from the user in this chat.

Reply to the user in the language they write in. Write the video's own text in the language of the voiceover and markdown (Bengali and English are both supported by the fonts below).

---

## PART 1. Intake: what to check first, and what to ask

Look at the attached files, then ask ONLY the questions whose answer is missing. Use AskUserQuestion (Yes/No or option buttons). If everything is present and clear, ask nothing and start building. Ask all needed questions in one round when possible.

| Situation | What to do |
|---|---|
| Markdown plan missing | Ask: "Attach your markdown instruction file, or describe the video in a few lines?" Without either, stop. |
| Voiceover mp3 missing | Ask Yes/No: "Do you have a voiceover mp3?" Yes: ask them to attach it. No: build a silent video timed from the markdown/SRT and say so. |
| mp3 present, SRT missing | Ask Yes/No: "Build without an SRT (timing is taken from the markdown scene durations and the audio length, sync is approximate) or with an SRT?" If they want the SRT: tell them to attach the .srt and wait. |
| SRT present, mp3 missing | Treat as the "mp3 missing" row. The SRT supplies the timing. |
| Orientation | Look in the markdown/message for `16:9`, `1920x1080`, `landscape` or `9:16`, `1080x1920`, `Shorts`, `Reels`. Found: use it, do not ask. Not found: ask "16:9 or 9:16?". |
| Brand (name, logo) | Needed for the outro and thumbnails. If the markdown or message already gives the platform names, do not ask for them. Otherwise ask which platform(s) the video is for: Facebook page, YouTube channel, another platform, or none. Then for each: its name, and "Do you have a logo? If yes, upload it now. If not, choose No logo." With a logo it goes into the outro card and thumbnail. Without one a circle with the first letter of the name is used. "None": no outro cards, only the closing line. |

Never ask about colours, fonts, style or links. They are fixed below or found by search.

---

## PART 2. Reading the inputs

1. Read the markdown fully (scene table, wording, tool names).
2. Read the SRT: every cue time is a sync point. Probe the mp3 with `ffprobe` for its exact duration.
3. Video length = audio length + about 0.6 s fade-out (unless the markdown says otherwise). Use 60 fps and 1920x1080 (16:9) or 1080x1920 (9:16).
4. If the user also sent a reference video, look at it only through a contact sheet (`ffmpeg -i ref.mp4 -vf fps=1/4,tile=4x4 sheet.png`) to learn layout and pace. Never copy its colours.

---

## PART 3. The design (identical in every video)

### Canvas
- Background: linear gradient 165deg `#07090B` to `#0D1117`, 150 tiny drifting star dots (radius 0.6 to 1.4 px, opacity 0.15 to 0.4, slow upward drift), plus two big blurred radial corner glows that move slowly (sin/cos of time). Glow one near the top-left, glow two near the bottom-right, opacity about 0.19 and 0.15.
- Glow colours change per chapter and cross-fade over about 1.2 s at chapter boundaries: intro/outro lime + red, setup amber-orange + lime-green, prompts/research indigo `#6366F1` + cyan, upload/analytics emerald + teal, safety amber + emerald.
- On top of everything: vignette (transparent 60% to rgba(0,0,0,0.30)), film grain (a small noise PNG, opacity 0.5; generate it with Python/PIL if none), and a final fade to black over the last 0.6 s.
- The top-left corner of the frame stays empty (no watermark, no logo).

### Palette
text `#F8FAFC`, dim `#A7B0BD`, lime `#C6F432` (main accent, one hero colour per frame), lime2 `#84CC16`, red `#EF4444`, amber `#F59E0B`, teal `#00C7B7`, cyan `#06B6D4`, emerald `#10B981`, purple `#A855F7`, pink `#EC4899`, green `#22C55E`, card `rgba(20,25,32,0.88)`, line `rgba(255,255,255,0.10)`, ink `#07090B`. Facebook blue `#1877F2` and YouTube red `#FF0033` only for those platforms.

### Fonts (install from npm, copy the woff2 files into `public/fonts`, load with FontFace and a unicode-range split)
`npm i @fontsource/hind-siliguri @fontsource/inter @fontsource/jetbrains-mono`
- Bengali: Hind Siliguri 500/600/700, file `hind-siliguri-bengali-<w>-normal.woff2`, family name `BN`, unicodeRange `U+0951-0952,U+0964-0965,U+0980-09FF,U+200C-200D,U+25CC`.
- Latin/UI: Inter 500/600/700/800, family `Inter`.
- Mono (URLs, code, prompts): JetBrains Mono 600/700, family `Mono`.
- CSS stacks: ui `BN, Inter, sans-serif`; mono `BN, Mono, monospace`. Never rely on system fonts. Block rendering until the fonts are loaded (`delayRender`).

### Layout (1920x1080)
- Section pill: top 40, right 56, 30 px text with an icon, frosted card, 1.5 px accent border at 50%, soft accent glow. Names the current chapter. Hidden in the intro and the outro.
- Content area y 190 to 940. Bottom caption pills y about 985 to 1000, 34 px text.
- Cards: 24 px radius, padding 34, `linear-gradient(155deg, rgba(255,255,255,0.065), transparent 42%)` over the card colour, 1.5 px border (accent at 55% or the line colour), shadow `0 30px 70px -24px rgba(0,0,0,0.75)` + accent glow 0.2 to 0.4.
- Text sizes: hero 84 to 120, card titles 40 to 56, body 28 to 34, mono 24 to 30. Single-line text is `nowrap`, so measure widths and keep 60 px from the frame edge.
- Browser mockup: macOS-style window, 1340x770 at (290,150) (or two 880x640 windows side by side). Title bar 76 px with three dots (`#FF5F56`, `#FFBD2E`, `#27C93F`) and an address bar (rounded, dark) whose URL types in at about 13 characters per second with a blinking caret. The page content is drawn with simple skeleton blocks and cards, never a real screenshot.
- 9:16 (1080x1920): same colours, fonts, cards, glows. Keep content inside the middle 75% vertically (platform UI covers the top and bottom), headline sizes about 1.4x, one card per row. Re-lay out coordinates for the tall canvas instead of scaling the landscape layout. Check stills carefully.

### Motion rules
- Everything is a pure function of time `t = frame / 60` (no CSS transitions, no random per frame).
- Entrance `In`: opacity + rise 44 px + scale from 0.92, 0.6 s ease-out, stagger siblings by 0.3 to 0.5 s. Exit: faster (0.22 s, ease-in, rises 36 px). Entered elements bob 3 px on a slow sine.
- Cursor: glides between waypoints with ease-in-out, ripple ring 0.5 s on click, 14% press-down scale.
- Typing 8 to 14 characters per second with a caret; pasted text appears at once with a lime flash.
- Counters ease to the value over 1.2 to 1.6 s; use tabular numerals; no thousands comma at 90 px or larger.
- Scene switch: 0.35 s fade-in from scale 0.985, 0.3 s fade-out. Never more than about 4 s without a new element entering.
- Icons: inline SVG only (stroke 1.8 to 2.2, round caps). No emoji.
- Sound (synthesised with numpy, no downloads): soft whoosh at each scene start, pop for card entrances, tick for typing/counters, click for mouse clicks, two-note chime for check marks, low pop for crossed-out/error stamps. SFX peak about -20 dB under the voice (voice -1 dB). Mix with ffmpeg `amix=normalize=0`.

### Core code (Remotion, TypeScript). Create these helpers first, then build scenes with them.

```ts
// theme.ts
import {Easing} from "remotion";
export const C = {bg0:"#07090B",bg1:"#0D1117",text:"#F8FAFC",dim:"#A7B0BD",lime:"#C6F432",lime2:"#84CC16",red:"#EF4444",
  amber:"#F59E0B",teal:"#00C7B7",cyan:"#06B6D4",emerald:"#10B981",purple:"#A855F7",pink:"#EC4899",fb:"#1877F2",yt:"#FF0033",
  green:"#22C55E",card:"rgba(20,25,32,0.88)",line:"rgba(255,255,255,0.10)",ink:"#07090B"};
export const F = {ui:"BN, Inter, sans-serif", mono:"BN, Mono, monospace"};
export const EASE = {out:Easing.bezier(0.22,1,0.36,1), inOut:Easing.bezier(0.65,0,0.35,1), in:Easing.bezier(0.55,0,1,0.45)};
```

```tsx
// ui.tsx
import React from "react";
import {interpolate, useCurrentFrame} from "remotion";
import {C, EASE, F} from "./theme";
export const useT = () => useCurrentFrame() / 60;
export const prog = (t:number,a:number,d:number,e=EASE.out) =>
  interpolate(t,[a,a+d],[0,1],{easing:e,extrapolateLeft:"clamp",extrapolateRight:"clamp"});
export const hex = (c:string,a:number)=>{ if(!c.startsWith("#")) return c; const n=parseInt(c.slice(1),16); return `rgba(${n>>16},${(n>>8)&255},${n&255},${a})`; };
export const In: React.FC<{at:number;out?:number;x?:number;y?:number;s?:number;d?:number;float?:number;style?:React.CSSProperties;children:React.ReactNode}> =
({at,out,x=0,y=44,s=0.92,d=0.6,float=3,style,children})=>{
  const t=useT(), p=prog(t,at,d), q=out===undefined?0:prog(t,out-0.22,0.22,EASE.in), bob=Math.sin((t-at)*1.7+at)*float*p;
  return <div style={{...style,opacity:p*(1-q),visibility:p<=0||q>=1?"hidden":"visible",
    transform:`translate(${(1-p)*x}px,${(1-p)*y-q*36+bob}px) scale(${s+(1-s)*p-q*0.04})`}}>{children}</div>;
};
export const Ctr: React.FC<{x?:number;y:number;children:React.ReactNode}> = ({x=960,y,children}) =>
  <div style={{position:"absolute",left:x,top:y,width:0,height:0}}><div style={{position:"absolute",left:0,top:0,
    transform:"translate(-50%,-50%)",display:"flex",justifyContent:"center",alignItems:"center",whiteSpace:"nowrap"}}>{children}</div></div>;
export const Card: React.FC<{w?:number;h?:number;accent?:string;glow?:number;pad?:number;children?:React.ReactNode;style?:React.CSSProperties}> =
({w,h,accent,glow=0.25,pad=34,children,style})=>(
  <div style={{position:"relative",width:w,height:h,boxSizing:"border-box",padding:pad,borderRadius:24,
    background:`linear-gradient(155deg,rgba(255,255,255,0.065),rgba(255,255,255,0) 42%),${C.card}`,
    border:`1.5px solid ${accent?hex(accent,0.55):C.line}`,
    boxShadow:`0 30px 70px -24px rgba(0,0,0,0.75),inset 0 1px 0 rgba(255,255,255,0.06)`+(accent?`,0 0 54px ${hex(accent,glow)}`:""),
    display:"flex",flexDirection:"column",alignItems:"center",justifyContent:"center",gap:16,textAlign:"center",...style}}>{children}</div>);
export const T: React.FC<{s?:number;w?:number;c?:string;mono?:boolean;children:React.ReactNode;style?:React.CSSProperties}> =
({s=44,w=700,c=C.text,mono,children,style})=>
  <div style={{fontFamily:mono?F.mono:F.ui,fontSize:s,fontWeight:w,color:c,lineHeight:1.38,whiteSpace:"nowrap",...style}}>{children}</div>;
export const Hi: React.FC<{c?:string;children:React.ReactNode}> = ({c=C.lime,children}) => <span style={{color:c}}>{children}</span>;
export const Pill: React.FC<{c?:string;solid?:boolean;s?:number;icon?:React.ReactNode;children:React.ReactNode}> =
({c=C.lime,solid,s=36,icon,children})=>(
  <div style={{display:"flex",alignItems:"center",gap:14,padding:`${s*0.28}px ${s*0.9}px`,borderRadius:999,
    background:solid?c:`linear-gradient(0deg,${hex(c,0.14)},${hex(c,0.14)}),${C.card}`,border:`1.5px solid ${hex(c,solid?1:0.6)}`,
    color:solid?C.ink:C.text,fontFamily:F.ui,fontSize:s,fontWeight:700,whiteSpace:"nowrap",lineHeight:1.4,
    boxShadow:`0 0 ${solid?48:26}px ${hex(c,solid?0.38:0.18)}`}}>{icon}{children}</div>);
export const typed = (t:number,at:number,s:string,cps=14)=>s.slice(0,Math.max(0,Math.min(s.length,Math.floor((t-at)*cps))));
```

Also build, in the same style: `Browser` (the mockup above, URL typing via `typed`), `Cursor` (waypoint list `[t,x,y][]` plus click times), `Cap` (bottom caption pills that swap by time), `Heading` (small chapter heading, y 120, 46 px dim), `Counter`, `Stamp` (check or cross that pops in with a ring), `Chip` (small rounded pill with an icon), `Skel` (skeleton block), and an `Icon` component with inline SVG paths (check, lock, shield, plug, search, calendar, upload, link, chart, bell, globe, doc, clock, comment).

### Outro (last scene)
One glass card per platform the user named, 760 px wide (two platforms: centres x 500 and 1420, y 520; one platform: centre; three: x 330, 960, 1590 at 560 px wide), 640 px tall, accent border/glow in the platform colour (Facebook blue, YouTube red, other platforms lime). Inside, top to bottom: logo in a 220 px circle with a 4 px accent ring and glow (no logo: same circle holding the first letter of the name, 110 px, accent colour), the name (52 px), a small label such as "Facebook Page" or "YouTube Channel" (28 px dim), then a pill button in the platform colour (Follow / Subscribe, translated to the video's language; for YouTube add a lime bell icon that rings once). Cards enter one after another about 7.5 s apart, the button pulses (scale 0.93) once about 2 s after the card lands. After the cards exit, a closing line ("See you in the next video!" or its translation) in lime, 118 px with glow, then the fade to black. "None" chosen: show only the closing line.

---

## PART 4. Build workflow

1. Setup: `npm init -y && npm i remotion @remotion/cli @remotion/bundler @remotion/renderer react react-dom` plus the fontsource packages. Put fonts, `grain.png`, the voiceover and any logo in `public/`.
2. Write `theme.ts`, `ui.tsx`, the extra helpers, then one scene file per chapter from the markdown's scene table; `index.tsx` registers the fonts, `Background`, the scene list (start times from the SRT), the section pills, the glow colour keyframes and `<Composition id="V" fps={60} width height durationInFrames={Math.round(END*60)}>`. Place mockup UI at absolute pixel coordinates so cursor targets are exact.
3. Audio-reactive waveforms (if a scene needs one): precompute the voice RMS per frame with Python and import it as JSON.
4. **Stills check before rendering (mandatory):** render half-size stills with `renderStill` at several times per scene (use `chrome-headless-shell` from `/opt/pw-browsers` if the default browser download fails), tile them into one image and look at it. Typical faults: clipped button text, overlapping counter digits, centred text inside cards, windows too close to the edge, 4+ seconds with only a heading. Fix, then render.
5. Render in chunks (about 12 chunks, concurrency 2 on a 2-CPU machine) with `remotion render ... --frames=a-b`, skipping finished chunks so a restart resumes; run in the background (`nohup`) and poll. Join the chunks with `ffmpeg -f concat`.
6. SFX: a numpy script writes a 48 kHz WAV with the sounds listed above at the cue times (scene starts, clicks, pops, chimes, ticks).
7. Encode: mix voice (-1 dB) + SFX, 2-pass x264 at a bitrate that keeps the file under the chat upload limit (about 28 MB for 30 MiB; roughly 400 kbps video for a 7-minute video, higher for short videos), AAC 128 kbps, `-movflags +faststart`.
8. Verify with `ffprobe` (resolution, fps, duration = audio + fade) and look at 2 to 3 frames from the final MP4. Send it with SendUserFile. File names: letters, digits, `.`, `_`, `-` only.
9. During long renders send short progress messages, since the user may be away.

---

## PART 5. After the video (automatic)

1. Ask Yes/No: "Make thumbnails, title, description and pinned comment?" If the user already asked for them, skip the question. No: stop.
2. Yes: ask "16:9 or 9:16 thumbnails?" (video's own orientation first, marked recommended).
3. Then make, without more questions:
   - **One thumbnail per platform the user named**, PNG, at the chosen size. Build each as an HTML page (1280x720, or 720x1280 for 9:16) and screenshot it with `chrome-headless-shell --force-device-scale-factor=1.5` (gives 1920x1080 or 1080x1920). Both thumbnails of one video are identical except for logo and name. Design: dark background with three soft glows (lime top-right, red bottom-left, orange bottom-right), top-left a 68 px circular logo plus the channel/page name (no logo: circle with the first letter), big two-line headline (white, second line lime with glow, 112 px in 16:9), two lime feature chips (lime fill, dark text, check icon), a lime-outline pill such as "link in the comment box", and on the right (16:9) or stacked below (9:16) three rounded cards naming the tools or points of the video, each with an icon and a one-line description. Look at each PNG before sending. Send with SendUserFile (`thumbnail_<platform>_16x9.png`).
   - **Title** (one main and one shorter alternative, under 100 characters) and **description** (two-paragraph summary, the links, chapter timestamps from the SRT/scene table, one closing line, 3 to 5 hashtags) for YouTube. The same kind of text for any other platform named.
   - **Pinned comment** with every link the video needs, numbered.
4. **Links must be real.** For every tool, site or URL the video mentions, run a web search first, open the result (WebFetch) when allowed, and use the official address found. If a site cannot be opened, say so and say where the link came from. Never invent a URL. Never add the user's own links unless they typed them in this chat.
5. Write all text so it reads like a person wrote it: plain verbs, specific facts, no "not X but Y" lines, no stock closers, no forced triples, no dash habit, no emoji in titles and descriptions. If a humanizer skill is listed, use it.
6. Finish with one short reply: what was sent, and what the user still has to supply or check (for example a prompt text the script says is "in the comment box").

---

## PART 6. Rules

- Reuse this design exactly: palette, fonts, card style, glow colour per chapter, section pill, outro structure, top-left corner empty.
- Keep on-screen claims consistent with the script. Mockup UI and sample numbers are illustrations: label sample data as such.
- Pace every step at the voiceover's speed so a beginner can follow.
- Files sent in chat stay under 30 MiB; re-encode (2-pass) or split bigger ones.
- WebFetch only opens URLs that a search result or the user supplied: search first, then fetch.
- Do not use any logo, name or link that the user did not give in this chat.
