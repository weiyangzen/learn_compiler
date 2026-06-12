# Research: sources/linux/sound/virtio/virtio_pcm_msg.c

## Purpose
This file implements the VirtIO PCM data-plane message transport. It slices ALSA vmalloc PCM buffers into period-sized scatter-gather messages, queues them to TX/RX virtqueues, and completes periods when the device returns buffers.

## Important APIs/Data Structures
`struct virtio_pcm_msg` contains the substream pointer, `virtio_snd_pcm_xfer` request, `virtio_snd_pcm_status` response, accumulated transfer length, and flexible scatterlist array. `enum pcm_msg_sg_index` fixes request/status/data SG positions. Exported APIs include `virtsnd_pcm_msg_alloc`, `virtsnd_pcm_msg_free`, `virtsnd_pcm_msg_send`, `virtsnd_pcm_msg_pending_num`, `virtsnd_pcm_tx_notify_cb`, `virtsnd_pcm_rx_notify_cb`, and `virtsnd_pcm_ctl_msg_alloc`.

## Control Flow
`virtsnd_pcm_msg_alloc` allocates one message per period and builds SG lists over the vmalloc buffer using `vmalloc_to_page`. `virtsnd_pcm_msg_send` maps a changed byte range onto period indexes, accumulates partial period writes, queues full messages with direction-specific readable/writable SG counts, increments `msg_count`, and conditionally notifies the virtqueue. Completion callbacks drain returned virtqueue buffers under the queue lock; `virtsnd_pcm_msg_complete` advances `hw_ptr`, resets message length, updates runtime delay from `latency_bytes`, schedules ALSA period work when transfer is enabled, or wakes `msg_empty` when stopping.

## Dependencies
It depends on ALSA PCM helpers, scatterlists, vmalloc page translation, VirtIO queue APIs, and control-message helpers from `virtio_card.h`.

## Integration Points
`virtio_pcm_ops.c` allocates/frees messages from ALSA hw callbacks and calls `virtsnd_pcm_msg_send` from playback/capture acknowledgements. `virtio_pcm.c` supplies the period-elapsed work item scheduled by completions.

## Risks
The code assumes period indexes derived from offset/bytes are valid for `vss->msgs`. Message lifetime is delicate during stop/release timeouts because the device may still complete queued buffers. SG construction over vmalloc memory must preserve physical contiguity boundaries and mark the final SG correctly.

## Test/Build Signals
Build requires VirtIO, ALSA, and scatterlist APIs. Runtime signals include successful full-period queuing, virtqueue completion interrupts, ALSA period wakeups, queue drain on stop, and absence of `failed to send I/O message` errors.
