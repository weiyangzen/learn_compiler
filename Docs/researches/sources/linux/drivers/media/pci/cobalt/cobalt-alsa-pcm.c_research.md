# Research: sources/linux/drivers/media/pci/cobalt/cobalt-alsa-pcm.c

## Purpose
Implements ALSA PCM capture and playback for Cobalt HDMI audio streams using the same VB2 queues that move audio DMA buffers through the media pipeline.

## Important APIs/Data Structures
The exported function is `snd_cobalt_pcm_create`. PCM operation tables are `snd_cobalt_pcm_capture_ops` and `snd_cobalt_pcm_playback_ops`. Hardware descriptors expose 48 kHz, 1-8 channel, S16_LE/S32_LE formats. Helpers `sample_cpy` and `pb_sample_cpy` map the FPGA's 8-channel sample layout to ALSA frames.

## Control Flow
Open configures runtime hardware, records the substream, increments stream-use counters, and starts a `vb2_thread` on the stream queue for the first user. Capture thread callback copies DMA audio samples into the ALSA runtime ring, updates `hwptr_done_capture`, and signals period elapsed. Playback thread callback copies from the ALSA ring into outgoing DMA buffers when `alsa_pb_channel` is active. Prepare resets ring counters, trigger starts/stops playback gating, and close stops the VB2 thread on the last user.

## Dependencies
Depends on ALSA PCM APIs, VB2 queue threading, Cobalt sysctrl reset bits, and the Cobalt stream/VB2 queue initialized by `cobalt-v4l2.c`. It uses DMA buffer virtual addresses from `vb2_plane_vaddr`.

## Integration Points
`cobalt-alsa-main.c` calls `snd_cobalt_pcm_create`. The VB2 queue and DMA descriptors are owned by `cobalt-v4l2.c` and `cobalt-omnitek.c`, while audio reset bits are defined in `cobalt-driver.h`.

## Risks
PCM ring-copy logic has multiple unit domains: ALSA frames, bytes, samples, and fixed 8 x 4-byte FPGA slots. Off-by-one or format-size mistakes can corrupt channel layout or period accounting. Playback uses `pb_count` and `pb_pos` in bytes but receives `samples`; concurrency depends on ALSA stream locks and the VB2 thread.

## Test/Build Signals
Build signals include ALSA and VB2 symbols resolving. Runtime tests should capture and play 48 kHz S16_LE and S32_LE audio, verify 1-8 channel layouts, observe period wakeups, and exercise open/close races with stream start/stop.
