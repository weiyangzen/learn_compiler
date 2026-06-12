# Research: sources/linux/drivers/media/usb/usbtv/usbtv-audio.c

## Purpose
This file implements the ALSA capture side of the Fushicai USBTV007 driver. It exposes the grabber's audio endpoint as a capture-only PCM device, starts and stops the device's bulk audio stream, and copies USB payload chunks into ALSA ring buffers.

## Important APIs/data structures
The central shared object is `struct usbtv`, especially `snd`, `snd_substream`, `snd_stream`, `snd_trigger`, `snd_bulk_urb`, `snd_buffer_pos`, and `snd_period_pos`. `snd_usbtv_digital_hw` defines the fixed PCM hardware contract: 48 kHz, stereo, signed 16-bit little-endian capture. `snd_usbtv_pcm_ops` provides ALSA callbacks for open, close, prepare, trigger, and pointer reporting.

## Control flow
`usbtv_audio_init()` initializes work state, creates an ALSA card, allocates a capture PCM, installs `snd_usbtv_pcm_ops`, configures a managed DMA buffer, and registers the card. ALSA trigger commands update `snd_stream` and schedule `snd_usbtv_trigger()`, which calls `usbtv_audio_start()` or `usbtv_audio_stop()` outside the PCM trigger path. `usbtv_audio_start()` allocates one bulk URB, allocates its transfer buffer, fills it for `USBTV_AUDIO_ENDP`, writes the audio setup register sequence, clears endpoint halt, and submits the URB. Completion in `usbtv_audio_urb_received()` validates status, skips 4-byte audio chunk headers, copies 240-byte chunk payloads into the ALSA runtime buffer with wraparound, updates period accounting under the PCM stream lock, reports elapsed periods, and resubmits the URB.

## Dependencies
This file depends on ALSA core/PCM APIs, Linux USB URB APIs, atomic/workqueue helpers, and the USBTV shared definitions in `usbtv.h`. Register writes are delegated to `usbtv_set_regs()` from `usbtv-core.c`.

## Integration points
The file is called from USB probe/disconnect through `usbtv_audio_init()` and `usbtv_audio_free()`. Video streaming calls `usbtv_audio_suspend()` and `usbtv_audio_resume()` while switching USB alternate settings, so audio URB ownership must coordinate with video startup. Userspace integration is through the ALSA capture device named `USBTV Audio Input`.

## Risks
The completion handler assumes `snd_substream` and its runtime are valid while streaming; teardown relies on ALSA close, scheduled work cancellation, and URB kill ordering. `usbtv_audio_start()` ignores failures from the register writes and URB submission, returning success once allocation succeeds. The copy loop assumes full device chunks and fixed 4-byte headers. Audio and video both manipulate the same USB interface state, making suspend/resume coordination important.

## Test/build signals
Build signals include successful compilation with ALSA, USB, and the USBTV driver enabled. Runtime signals include ALSA card registration, successful PCM open at 48000 Hz stereo S16_LE, trigger start creating and resubmitting the bulk URB, advancing PCM pointer values, period elapsed notifications, clean stop/free without dangling URBs, and no repeated unknown audio URB status warnings.
