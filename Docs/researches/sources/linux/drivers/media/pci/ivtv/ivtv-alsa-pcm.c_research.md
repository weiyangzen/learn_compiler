# Research: sources/linux/drivers/media/pci/ivtv/ivtv-alsa-pcm.c

## Purpose
This file implements the ALSA PCM capture device backed by the ivtv PCM encoder stream. It starts/stops the ivtv V4L2 PCM stream on ALSA open/close and copies announced PCM packets into ALSA's capture ring buffer.

## Important APIs/Data Structures
The public entry point is `snd_ivtv_pcm_create()`. Static operations include `snd_ivtv_pcm_capture_open()`, `snd_ivtv_pcm_capture_close()`, `snd_ivtv_pcm_prepare()`, `snd_ivtv_pcm_trigger()`, `snd_ivtv_pcm_pointer()`, and `ivtv_alsa_announce_pcm_data()`. `snd_ivtv_hw_capture` advertises 48 kHz, stereo, signed 16-bit little-endian, interleaved mmap-capable capture.

## Control Flow
PCM creation allocates one capture-only ALSA PCM device and installs `snd_ivtv_pcm_capture_ops`. On open, the code serializes with the ivtv lock, initializes ivtv on first open, claims the PCM stream, sets runtime hardware constraints, stores the substream, installs `itv->pcm_announce_callback`, marks the stream as streaming, and starts V4L2 encode. ivtv calls the announce callback with PCM data; the callback copies data into the runtime DMA area with wraparound handling, updates `hwptr_done_capture`, and calls `snd_pcm_period_elapsed()` when a period completes. Close stops and releases the ivtv stream and clears the callback.

## Dependencies
The file depends on ivtv driver, queue, stream, and fileops APIs, ALSA core/PCM APIs, and `struct snd_ivtv_card`.

## Integration Points
`ivtv-alsa-main.c` calls `snd_ivtv_pcm_create()` during ALSA card setup. The main ivtv streaming code integrates by invoking `itv->pcm_announce_callback`.

## Risks
The callback copies into `runtime->dma_area` and updates ALSA positions while stream state can change; pointer updates use ALSA stream locking but the callback-substream lifetime must remain valid. Open path has an early return when already streaming that may leave new runtime setup limited. Period and buffer arithmetic depends on frame stride being nonzero and packet sizes aligning to frames.

## Test/Build Signals
Build signals include ALSA PCM symbol resolution. Runtime signals include successful ALSA capture open, ivtv stream claim/start, increasing PCM pointer, period elapsed notifications, and clean stream stop/release on close.
