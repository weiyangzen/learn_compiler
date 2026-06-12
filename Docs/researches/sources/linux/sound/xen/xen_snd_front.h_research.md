# Research: sources/linux/sound/xen/xen_snd_front.h

## Purpose
This header defines the top-level Xen sound frontend state and the stream-command API shared between the ALSA layer and XenBus/backend-command implementation.

## Important APIs/Data Structures
`struct xen_snd_front_info` holds the `xenbus_device`, ALSA `card_info`, number and array of event-channel pairs, and parsed `xen_front_cfg_card`. Function prototypes cover hardware-parameter query, prepare/open, close, write, read, and trigger.

## Control Flow
The header's API expresses the normal stream lifecycle: query constraints, prepare with a shared buffer, transfer playback/capture bytes, trigger backend start/stop/resume/pause, and close.

## Dependencies
It includes `xen_snd_front_cfg.h` and forward-declares event-channel, shared-buffer, and protocol request structures.

## Integration Points
`xen_snd_front.c` implements the prototypes. `xen_snd_front_alsa.c` consumes them from PCM callbacks. `xen_snd_front_evtchnl.c` owns the `evt_pairs` referenced here.

## Risks
The top-level state ties together XenBus lifetime and ALSA card lifetime; stale pointers during disconnect must be avoided by the disconnect/fini paths.

## Test/Build Signals
Compile checks cross-file function signatures. Runtime validation is successful ALSA card creation and stream I/O through the exported API.
