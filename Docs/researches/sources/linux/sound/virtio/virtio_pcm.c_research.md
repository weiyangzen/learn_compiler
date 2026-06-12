# Research: sources/linux/sound/virtio/virtio_pcm.c

## Purpose
This file discovers VirtIO PCM streams, converts device-advertised PCM capabilities into ALSA hardware descriptors, creates ALSA PCM devices, and dispatches device PCM events. It is the configuration and device-construction layer for the virtio-snd PCM implementation.

## Important APIs/Data Structures
The main exported APIs are `virtsnd_pcm_validate`, `virtsnd_pcm_parse_cfg`, `virtsnd_pcm_build_devs`, `virtsnd_pcm_event`, `virtsnd_pcm_find`, and `virtsnd_pcm_find_or_create`. Module parameters `pcm_buffer_ms`, `pcm_periods_min`, `pcm_periods_max`, `pcm_period_ms_min`, and `pcm_period_ms_max` bound runtime buffer and period constraints. `g_v2a_format_map` and `g_v2a_rate_map` translate VirtIO format/rate bits into ALSA `snd_pcm_hardware` fields.

## Control Flow
Driver initialization calls `virtsnd_pcm_validate` to reject inconsistent period/buffer module parameters. `virtsnd_pcm_parse_cfg` reads `streams` from `virtio_snd_config`, allocates `snd->substreams`, initializes locks/work/wait queues, queries `VIRTIO_SND_R_PCM_INFO`, builds each substream's ALSA `hw`, assigns direction, and counts streams per function node. `virtsnd_pcm_build_devs` creates one ALSA PCM per VirtIO node, allocates playback/capture substream pointer arrays, attaches kernel substreams back to `virtio_pcm_substream`, installs `virtsnd_pcm_ops`, and uses managed vmalloc PCM buffers. `virtsnd_pcm_event` handles interrupt-context period/xrun notifications, currently recording xrun state while period-elapsed events are left for message completion handling.

## Dependencies
It depends on VirtIO config access, VirtIO sound protocol definitions reached through `virtio_card.h`, ALSA PCM core, workqueues, spinlocks, and managed device allocation.

## Integration Points
`virtio_card` owns `snd->pcm_list`, `snd->substreams`, and control-message querying. `virtio_pcm_ops.c` consumes the hardware descriptors and substream state. `virtio_pcm_msg.c` drives period completion and calls the work item initialized here.

## Risks
Incorrect VirtIO capability bits can produce invalid ALSA constraints; this file validates channel, format, and rate ranges but trusts many other device fields. Period-elapsed VirtIO events are not implemented here, so transport mode assumptions matter. Device grouping by node ID means duplicate or inconsistent node data can affect PCM numbering.

## Test/Build Signals
Build coverage comes through the virtio-snd module build. Runtime signals include ALSA PCM device creation, `dev_err` messages for invalid stream info, and playback/capture tests that exercise negotiated formats/rates and xrun event handling.
