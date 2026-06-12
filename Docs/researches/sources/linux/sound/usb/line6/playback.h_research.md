# Research: sources/linux/sound/usb/line6/playback.h

## Purpose
`playback.h` declares the shared Line 6 USB playback interface used by the Line 6 PCM core and device-specific drivers. It exposes playback PCM operations and URB setup/submission entry points while also defining a TonePort buffer-clearing workaround.

## Important APIs/Data Structures
- `USE_CLEAR_BUFFER_WORKAROUND` enables clearing completed output buffers to avoid repeated monitored input on some TonePort full-duplex setups.
- `snd_line6_playback_ops` is the exported ALSA `struct snd_pcm_ops` for playback streams.
- `line6_create_audio_out_urbs()` allocates playback URBs for a `struct snd_line6_pcm`.
- `line6_submit_audio_out_all_urbs()` submits the available playback URB queue.
- The header depends on `struct snd_line6_pcm` from the Line 6 driver/PCM layer.

## Control Flow
Consumers include this header during PCM initialization or device startup. The PCM code registers `snd_line6_playback_ops` with ALSA, calls `line6_create_audio_out_urbs()` while constructing stream resources, and calls `line6_submit_audio_out_all_urbs()` when output streaming must be primed.

## Dependencies
- `<sound/pcm.h>` for ALSA PCM operation types.
- `driver.h` for Line 6 core type declarations and constants.
- Implementation is in `playback.c`; capture and PCM code call into it.

## Integration Points
The header is the small contract between product drivers such as POD and TonePort and the shared Line 6 playback implementation. The workaround macro is consumed inside `audio_out_callback()` in `playback.c`, making this header part of the behavior configuration as well as the API surface.

## Risks
- The workaround is compile-time and global for this source, so changing it affects all Line 6 playback users built with this code.
- API users must call these functions under the locking assumptions documented in `playback.c`; the header itself does not encode those constraints.
- Only declarations are present, so mismatches with `struct snd_line6_pcm` lifetime are guarded by callers and the implementation.

## Test/Build Signals
Build signals are unresolved-symbol or prototype mismatches in Line 6 PCM builds. Runtime coverage comes indirectly from any device using `snd_line6_playback_ops`, especially TonePort full-duplex monitoring where the clear-buffer workaround is intended to suppress repeated stale output.
