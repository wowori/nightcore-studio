# nightcore studio

A simple, cozy web app for making nightcore and daycore remixes right in the browser. No server, no dependencies — just open `index.html`.

## Features

- **Presets** — nightcore, daycore, hard nightcore, мини, slowed (configs from a popular Telegram bot)
- **5 parameters** — speed, bass, treble, volume, flanger
- **Dynamic theme** — accent color smoothly interpolates between purple and orange based on the parameter mix
- **Smooth slider animations** — custom animated thumb with CSS transitions
- **Waveform** — peak-based visualization that recolors live with the theme
- **Trim** — drag handles on the waveform to crop the track
- **Built-in player** — play/pause, seek bar, time display
- **Rerender button** — force a fresh render with current parameters
- **WAV export** — download the rendered remix

## Usage

1. Open `index.html` in any modern browser (Chrome, Edge, Firefox, Safari).
2. Click or drag an audio file into the drop zone.
3. Adjust sliders or pick a preset.
4. Press play, or download as WAV.

Everything runs locally — audio never leaves your machine.

## Tech

- Plain HTML + CSS + JavaScript, no build step
- Web Audio API: `OfflineAudioContext` for rendering, `AudioContext` for live playback
- HSL color interpolation through CSS `@property` for smooth color transitions
