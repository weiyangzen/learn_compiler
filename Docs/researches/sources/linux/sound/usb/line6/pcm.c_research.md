# Research: sources/linux/sound/usb/line6/pcm.c

## Purpose
`pcm.c` implements the shared Line 6 PCM layer: ALSA PCM creation, stream acquisition/release, trigger handling, buffer allocation, mixer controls, URB cleanup, disconnect synchronization, and prepare/pointer callbacks.

## Important APIs/data structures
Public functions include `line6_init_pcm()`, `line6_pcm_disconnect()`, `line6_pcm_acquire()`, `line6_pcm_release()`, `snd_line6_trigger()`, `snd_line6_prepare()`, `snd_line6_hw_params()`, `snd_line6_hw_free()`, and `snd_line6_pointer()`. It uses `struct snd_line6_pcm` and `struct line6_pcm_stream` from `pcm.h`.

## Control flow
Initialization creates a duplex ALSA PCM, allocates `snd_line6_pcm`, records max packet sizes, creates playback/capture URBs, and adds mixer controls. hw_params acquires a stream buffer and stores period bytes; hw_free releases it. Trigger starts/stops grouped PCM streams and starts playback helper traffic for capture devices needing output. Stream start submits all free URBs only when no active/unlink URBs remain. Release stops duplex streams and frees buffers when no mode remains open. Prepare resets counters once per grouped prepare.

## Dependencies
It depends on ALSA PCM/control APIs, USB URB APIs, Line 6 `driver.h`, `capture.h`, and `playback.h`.

## Integration points
Capture and playback files provide URB creation/submission and PCM ops. Device-family private init code calls `line6_init_pcm()` when `LINE6_CAP_PCM` is present. Disconnect calls `line6_pcm_disconnect()`.

## Risks
Opened/running bitsets multiplex PCM, monitor, impulse, and capture-helper users over one hardware stream. Incorrect release can free buffers while a helper still runs. Group triggers must keep capture/playback helper state consistent. URB stop waits have finite timeout.

## Test/build signals
Runtime signals include control creation, valid max packet sizes, clean URB unlink on stop/disconnect, correct pointer movement, and no timeout clearing active URBs.
