# Research: sources/linux/sound/usb/line6/playback.c

## Purpose
`playback.c` implements the Line 6 USB playback side of the shared ALSA PCM engine. It prepares isochronous output URBs from an ALSA ring buffer, applies Line 6-specific software volume, optional software monitoring, and impulse-test behavior, then keeps the USB output queue filled from URB completion callbacks.

## Important APIs/Data Structures
- `snd_line6_playback_ops` is the exported ALSA playback operation table.
- `line6_create_audio_out_urbs()` allocates and initializes playback isochronous URBs.
- `line6_submit_audio_out_all_urbs()` fills all available playback URBs.
- `submit_audio_out_urb()` is the central producer that chooses a free URB, computes packet sizes, copies PCM data or silence, applies transforms, and submits it.
- `audio_out_callback()` is the playback completion handler and period-elapsed driver.
- `struct snd_line6_pcm` supplies stream state, URB arrays, active/unlink bitmaps, sample positions, format properties, volume fields, and capture-side monitor buffers.

## Control Flow
Playback open installs hardware constraints from `line6pcm->properties`, especially ratden rate constraints, and the shared PCM callbacks handle hw params, prepare, trigger, and pointer. Startup code calls `line6_create_audio_out_urbs()` to allocate URBs with the device audio-out endpoint. When playback runs, `line6_submit_audio_out_all_urbs()` repeatedly calls `submit_audio_out_urb()`.

`submit_audio_out_urb()` computes the URB packet length using the first rate entry and prior capture feedback (`prev_fsize`) when present. If ALSA playback is active and not paused, it copies frames from `runtime->dma_area`, wrapping across the ring buffer boundary when needed, updates `out.pos`, and applies `change_volume()`. Otherwise it sends silence. Under the capture lock it may build an impulse-test signal and copy it to capture accounting, or mix `prev_fbuf` into playback for software monitoring on devices without hardware monitoring. It then submits the URB with `GFP_ATOMIC` and marks the index active on success.

`audio_out_callback()` clears the buffer under the TonePort workaround, finds the completed URB index, updates completed position and active bits, detects shutdown/unlink conditions, immediately submits a replacement URB, and calls `snd_pcm_period_elapsed()` when accumulated output bytes cross the ALSA period boundary.

## Dependencies
- Linux USB URB APIs: `usb_alloc_urb()`, `usb_sndisocpipe()`, `usb_submit_urb()`, `usb_urb_ep_type_check()`.
- ALSA PCM APIs and runtime fields from `<sound/pcm.h>`.
- Line 6 local headers: `capture.h`, `driver.h`, `pcm.h`, and `playback.h`.
- Capture helpers `line6_capture_copy()` and `line6_capture_check_period()` for impulse-test capture feedback.

## Integration Points
This file is the playback half used by product drivers that call `line6_init_pcm()`. Product files define `line6_pcm_properties`, endpoints, capabilities such as `LINE6_CAP_HWMON`, and stream flags such as `LINE6_CAP_IN_NEEDS_OUT`. The PCM core in `pcm.c` supplies the shared prepare/trigger/pointer functions referenced by `snd_line6_playback_ops`.

## Risks
- Packet sizing assumes `LINE6_ISO_PACKETS == 1`; the source has an explicit TODO warning.
- `submit_audio_out_urb()` returns `0` even after `usb_submit_urb()` fails, so callers rely on logged errors and active bit state rather than a direct failure return.
- Software sample scaling must preserve endian and 16-bit versus 24-bit packed formats; unsupported frame widths are silently left unchanged.
- Playback and capture coordination touches both output and input locks, so ordering must stay consistent with the capture path.
- The clear-buffer workaround is device-behavior driven and can hide stale data problems while adding extra memory writes.

## Test/Build Signals
Build coverage comes from `CONFIG_SND_USB_LINE6` and product drivers that link the shared Line 6 PCM code. Runtime signals include stable ALSA playback, correct period notifications, no `URB out #... submission failed` messages, no `driver bug: urb_size = 0` logs, functioning monitor volume, and correct behavior for pause and ring-buffer wraparound.
