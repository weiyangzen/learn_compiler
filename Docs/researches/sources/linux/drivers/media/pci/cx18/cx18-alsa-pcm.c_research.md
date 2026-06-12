# Research: sources/linux/drivers/media/pci/cx18/cx18-alsa-pcm.c

## Purpose
Implements the ALSA PCM capture device for cx18's CX23418 PCM encoder stream.

## Important APIs/Data Structures
Exports `snd_cx18_pcm_create` and `cx18_alsa_announce_pcm_data`. Defines `snd_cx18_hw_capture` for 48 kHz stereo S16_LE capture. PCM ops include open, close, prepare, trigger, and pointer callbacks.

## Control Flow
PCM open serializes on the cx18 V4L2 lock, claims the PCM encoder stream, sets ALSA hardware constraints and callback state, installs `cx->pcm_announce_callback`, sets stream flags, and starts V4L2 encode streaming. Mailbox/stream code later calls `cx18_alsa_announce_pcm_data`, which copies bytes into the ALSA runtime ring, updates hardware and period pointers, and signals period elapsed. Close stops the encode stream, clears streaming flags, releases the stream, and removes the callback.

## Dependencies
Depends on ALSA PCM APIs, cx18 stream claiming/start/stop/release helpers, `cx18_queue`/stream/fileops headers, and `struct snd_cx18_card` locking from `cx18-alsa.h`.

## Integration Points
Created by `cx18-alsa-main.c`. Data arrives through `cx->pcm_announce_callback`, documented in the header as used by mailbox code. Stream state is shared with the main V4L2 encoder stream array.

## Risks
Open sets streaming flags and stream ownership; failures after claiming must leave stream state consistent. `snd_cx18_pcm_trigger` returns success for all commands, so ALSA trigger semantics are minimal. Ring pointer updates in announce use `snd_pcm_stream_lock` while pointer reads use `cxsc->slock`, so lock consistency should be reviewed.

## Test/Build Signals
Runtime tests should open ALSA capture, verify the cx18 PCM stream starts, record 48 kHz stereo S16_LE audio, observe period wakeups, and close/reopen without busy flags or stale callbacks.
