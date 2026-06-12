# Research: sources/linux/drivers/media/usb/go7007/snd-go7007.c

## Purpose
`snd-go7007.c` adds an ALSA PCM capture interface for GO7007 boards with audio. It receives audio chunks from the GO7007 transport layer, copies them into ALSA's runtime buffer, tracks the PCM hardware pointer, and signals period completion while capture is active.

## Important APIs/Data Structures
- `struct go7007_snd` stores ALSA card/PCM pointers, active substream, spinlock, write index, hardware pointer, available frames, and capture flag.
- `go7007_snd_capture_hw` exposes fixed 48 kHz stereo signed 16-bit little-endian capture with vmalloc-backed buffers.
- `parse_audio_stream_data()` is assigned to `go->audio_deliver` during `hw_params`.
- `go7007_snd_capture_ops` implements open, close, hw_params, hw_free, prepare, trigger, and pointer callbacks.
- `go7007_snd_init()` creates and registers the ALSA card and PCM.
- `go7007_snd_remove()` disconnects the card and releases the V4L2 device reference when closed.

## Control Flow
During ALSA open, the driver permits one active substream and installs the hardware constraints. `hw_params` connects the GO7007 audio callback; `hw_free` disconnects it. Incoming USB audio data enters `parse_audio_stream_data()`, advances the ring pointer under a spinlock, copies data with wraparound handling into `runtime->dma_area`, and calls `snd_pcm_period_elapsed()` whenever enough frames are available and capture is running. Trigger start/stop toggles capture state and resets counters on stop. Initialization registers a low-level ALSA device, creates a capture-only PCM, sets managed vmalloc buffers, registers the card, stores `go->snd_context`, and takes a V4L2 device reference.

## Dependencies
- ALSA core and PCM APIs.
- GO7007 private state for `audio_deliver`, `snd_context`, device name, and V4L2 lifetime reference.
- The USB transport path in `go7007-usb.c`, which calls `go->audio_deliver()` from audio URB completions.

## Integration Points
The GO7007 registration path calls `go7007_snd_init()` only for boards with audio. `go7007-usb.c` removes the sound device during disconnect when `go->audio_enabled` is true. Audio streaming is synchronized with video streaming because audio URBs are submitted by the same transport stream-start operation.

## Risks
- The PCM format is fixed at 48 kHz stereo S16_LE; boards with different audio rates would need matching changes in firmware and ALSA constraints.
- `parse_audio_stream_data()` assumes `gosnd->substream` and `runtime` are valid whenever `go->audio_deliver` is set.
- The static `dev` index is monotonic and not decremented on removal, which can exhaust card slots across many device attach/detach cycles.
- Buffer accounting is simple and does not explicitly handle large overruns beyond ring wrap copying.

## Test/Build Signals
- Build requires ALSA support and exported GO7007 symbols.
- Runtime validation includes ALSA card creation, opening one capture substream, starting capture while video streaming, receiving period notifications, and disconnecting while the PCM is open.
- Expected module parameters are `index`, `id`, and `enable`.
