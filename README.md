# Ember Local AI — V38

A chat-first, on-device voice companion for Chrome and compatible browsers. Includes local LLM inference, persistent memories, speech recognition and Supertonic streaming speech.

## Run

Open the hosted index.html over HTTPS (for example with GitHub Pages), with ember-worker.js in the same directory. Model downloads require internet access initially. No paid AI API is needed.

## V38

- Stop voice from the composer or playback queue, or press Escape. Text generation continues.
- The avatar displays a live spectrum, waveform rings, and particles driven by Supertonic's actual audio signal.
- Existing memory, transcription and chat engines are retained.
- Ambient motion settings and reduced-motion preferences are respected.

Browser autoplay restrictions may require one interaction to enable audio. Models run locally after loading; availability and performance depend on device resources and browser support.
