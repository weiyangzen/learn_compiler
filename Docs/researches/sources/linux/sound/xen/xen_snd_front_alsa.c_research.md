# Research: sources/linux/sound/xen/xen_snd_front_alsa.c

## Purpose
This file maps the Xen paravirtual sound backend to ALSA PCM devices. It creates the ALSA card/PCM instances, negotiates hardware constraints with the backend, manages shared audio buffers, and implements playback/capture copy operations.

## Important APIs/Data Structures
Private structures are `xen_snd_front_pcm_stream_info`, `xen_snd_front_pcm_instance_info`, and `xen_snd_front_card_info`. `ALSA_SNDIF_FORMATS` maps ALSA sample formats to Xen protocol values. Exported APIs are `xen_snd_front_alsa_init`, `xen_snd_front_alsa_fini`, and `xen_snd_front_alsa_handle_cur_pos`. PCM ops are `snd_drv_alsa_playback_ops` and `snd_drv_alsa_capture_ops`.

## Control Flow
ALSA init creates a card, allocates PCM instance state from parsed XenStore config, creates each PCM, assigns playback/capture ops, and registers the card. `alsa_open` installs per-stream hardware constraints, binds the stream to its event-channel pair, connects channels, and adds dynamic hw rules. The hw rule sends `XENSND_OP_HW_PARAM_QUERY` to refine formats, rates, channels, period, and buffer sizes. `hw_params` allocates pages, builds a Xen page-directory shared buffer, and maps grants. `prepare` sends `XENSND_OP_OPEN` once. Playback copy fills the shared buffer then sends `WRITE`; capture sends `READ` then copies data to userspace. Backend current-position events update `hw_ptr` and raise `snd_pcm_period_elapsed`.

## Dependencies
It depends on ALSA core/PCM params, XenBus device context, Xen frontend page-directory shared buffers, Xen sound protocol format constants, and event-channel pairs.

## Integration Points
The XenBus file calls `xen_snd_front_alsa_init/fini` on backend connect/disconnect. Event IRQ handling calls `xen_snd_front_alsa_handle_cur_pos`. Stream operations are delegated to `xen_snd_front.c`.

## Risks
Mmap is intentionally not implemented because backend transfer acknowledgement is required. Shared-buffer allocation has multiple resources that must unwind correctly. Period elapsed logic depends on monotonic backend position deltas and can miss exact equality because it checks `out_frames > period_size`.

## Test/Build Signals
Build requires ALSA and Xen shared-buffer APIs. Runtime signals include card registration, successful dynamic hw-constraint queries, stream open/close, playback/capture copy paths, current-position events, and proper cleanup on backend disconnect.
