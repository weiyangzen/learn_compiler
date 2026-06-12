# Research: sources/linux/sound/usb/line6/capture.h

## Purpose
`capture.h` declares Line 6 capture-side PCM operations and helper functions used by the common PCM layer.

## Important APIs/data structures
It exposes `snd_line6_capture_ops`, `line6_capture_copy()`, `line6_capture_check_period()`, `line6_create_audio_in_urbs()`, and `line6_submit_audio_in_all_urbs()`.

## Control flow
No executable flow exists. The PCM layer uses these declarations while initializing capture URBs and assigning ALSA capture callbacks.

## Dependencies
The header includes ALSA PCM declarations plus Line 6 `driver.h` and `pcm.h`.

## Integration points
`pcm.c` includes this header to create capture URBs, submit them on stream start, and install `snd_line6_capture_ops`. Capture completion logic in `capture.c` updates shared `snd_line6_pcm` fields.

## Risks
Functions accept raw frame buffers and sizes; callers must ensure they are from valid USB isochronous packets and match configured channel/sample width assumptions.

## Test/build signals
Compile-time signals include missing `struct snd_line6_pcm` definitions or callback signature drift. Runtime behavior is tested through capture stream start, buffer copy, and period notifications.
