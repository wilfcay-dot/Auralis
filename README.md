# AURALIS — free starter project

This is the first AURALIS website prototype.

## What it includes
- Responsive ChatGPT-inspired chat interface
- New chat and recent chat list
- Local chat history stored in this browser
- Optional in-browser AI using WebLLM (no paid AI API key)
- No passwords, API keys, or paid backend services

## Important limitations
- The local AI requires a browser/device that supports WebGPU. Not every iPhone/iPad browser supports the required features.
- The first model download can be large and uses your internet data and device storage.
- The selected small model may be less capable and slower than ChatGPT.
- This starter does not yet include internet search, image generation, voice, cloud sync, or multi-user accounts.
- Chat history is stored only in the current browser on the current device.

## Preview / publish
Upload `index.html` to a static hosting service that supports static sites, or open it in an online HTML editor. For the WebLLM module import to work, serve it from HTTPS or localhost rather than opening the file directly.

## Next development steps
1. Test the interface on your device.
2. Check WebGPU compatibility and whether the local model can load.
3. Add installable PWA support and offline assets.
4. Add optional search, voice, file tools and sync only where a genuinely free option is available.

No hosting provider or third-party service is guaranteed to remain free forever. Review their current limits before publishing.
