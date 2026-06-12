# Research: sources/linux/sound/xen/xen_snd_front_cfg.h

## Purpose
This header defines the parsed Xen sound card configuration model used by the XenBus, event-channel, and ALSA layers.

## Important APIs/Data Structures
`struct xen_front_cfg_stream` records a global stream index, its XenStore path, and per-stream ALSA hardware limits. `struct xen_front_cfg_pcm_instance` records one PCM device name/id, inherited hardware constraints, and playback/capture stream arrays. `struct xen_front_cfg_card` records card names, card-wide hardware defaults, and PCM instances. `xen_snd_front_cfg_card` is the parser entry point.

## Control Flow
The config parser fills these structures before event channels or ALSA PCMs are created. Later layers iterate the same arrays to allocate channels and instantiate PCMs.

## Dependencies
It depends on ALSA core and PCM types and forward-declares `xen_snd_front_info`.

## Integration Points
`xen_snd_front.c` owns the top-level call. `xen_snd_front_evtchnl.c` reads stream indexes and XenStore paths. `xen_snd_front_alsa.c` reads PCM names, device IDs, stream counts, and constraints.

## Risks
The global stream index must match `front_info->evt_pairs`; any mismatch maps ALSA streams to wrong backend channels.

## Test/Build Signals
Compilation validates struct use across layers. Runtime validation is matching ALSA PCM topology and event-channel publication for every parsed stream.
