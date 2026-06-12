# Research: sources/linux/sound/usb/line6/pcm.h

## Purpose
`pcm.h` defines Line 6 PCM constants, stream mode flags, PCM property/state structures, and shared PCM function declarations.

## Important APIs/data structures
Important constants include `LINE6_ISO_PACKETS`, `LINE6_ISO_INTERVAL`, and `LINE6_IMPULSE_DEFAULT_PERIOD`. Enums define stream users (`LINE6_STREAM_PCM`, monitor, impulse, capture helper) and flags (`LINE6_FLAG_PAUSE_PLAYBACK`, prepared). `struct line6_pcm_properties` carries ALSA hardware capabilities and rate constraints. `struct line6_pcm_stream` tracks URBs, buffers, positions, period accounting, active/unlink masks, locks, and open/running bitsets. `struct snd_line6_pcm` combines capture/playback streams, mixer volumes, packet sizes, and flags.

## Control flow
No executable flow exists. The structures support acquisition, trigger, URB completion, buffer copy, monitoring, impulse-response generation, and disconnect flows in `pcm.c`, `capture.c`, and playback code.

## Dependencies
It includes ALSA PCM declarations and Line 6 `driver.h`.

## Integration points
Device-family modules pass `line6_pcm_properties` into `line6_init_pcm()`. Capture/playback code accesses stream fields directly for URB scheduling and period notifications.

## Risks
The `get_substream` macro assumes ALSA PCM stream indexes. Shared stream bitsets require strict locking with `state_mutex` and per-stream spinlocks. Changing `LINE6_ISO_PACKETS` would break assumptions called out in capture code.

## Test/build signals
Build catches structure field drift across Line 6 PCM files. Runtime tests should cover PCM, monitor/helper, impulse, grouped trigger, and disconnect paths.
