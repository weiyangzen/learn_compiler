# Research: sources/linux/sound/virtio/virtio_pcm_ops.c

## Purpose
This file provides ALSA `snd_pcm_ops` for virtio-snd playback and capture streams. It translates ALSA runtime parameters into VirtIO control requests, manages stream start/stop/release, and bridges ALSA indirect PCM acknowledgements to VirtIO I/O messages.

## Important APIs/Data Structures
`g_a2v_format_map` and `g_a2v_rate_map` convert ALSA formats/rates to VirtIO protocol bits. The private helpers include `virtsnd_pcm_dev_set_params`, `virtsnd_pcm_hw_params`, `virtsnd_pcm_prepare`, `virtsnd_pcm_trigger`, `virtsnd_pcm_sync_stop`, playback/capture pointer functions, and playback/capture ack functions. The exported object is `const struct snd_pcm_ops virtsnd_pcm_ops[]`, with separate entries for playback and capture.

## Control Flow
Open installs hardware constraints and calls `virtsnd_pcm_sync_stop` to recover stale queues. `hw_params` rejects non-empty queues, sends `PCM_SET_PARAMS`, frees stale messages, and allocates one message per period. `prepare` resets buffer accounting or reapplies parameters after suspend, clears transfer state, and sends `PCM_PREPARE`. `trigger` starts transfer, prequeues capture buffers, sends `PCM_START`, or disables transfer and sends `PCM_STOP` for stop/suspend/pause. `sync_stop` sends `PCM_RELEASE`, then waits for `msg_empty` to confirm all queued messages completed. Pointer and ack callbacks use `snd_pcm_indirect_*` helpers around `vss->hw_ptr`.

## Dependencies
It depends on ALSA PCM params/indirect helpers, VirtIO sound control messages, `virtio_pcm_msg.c` message APIs, and queue helpers from `virtio_card.h`.

## Integration Points
Installed by `virtsnd_pcm_build_devs` in `virtio_pcm.c`. The ops call into the control queue for state commands and into TX/RX virtqueues for data movement. Completion updates come back through `virtio_pcm_msg.c`.

## Risks
The visible source contains duplicated local declarations/assignments in `virtsnd_pcm_dev_set_params` and `virtsnd_pcm_trigger`, which would be compile or maintenance hazards if not intentional in this snapshot. Stop/release timeouts can leave messages unsafe to free. Capture start queues the whole buffer immediately, so buffer sizing and backend response ordering are important.

## Test/Build Signals
Compile coverage should catch duplicate declarations and signature drift. Runtime tests should cover repeated `hw_params`, pause/resume, suspend prepare, stop timeout handling, playback ack, capture ack, and queue-empty release.
