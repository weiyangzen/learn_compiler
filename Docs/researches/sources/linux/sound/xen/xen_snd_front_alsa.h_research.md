# Research: sources/linux/sound/xen/xen_snd_front_alsa.h

## Purpose
This header exposes the ALSA-facing lifecycle and event callback for the Xen sound frontend.

## Important APIs/Data Structures
It forward-declares `struct xen_snd_front_info` and declares `xen_snd_front_alsa_init`, `xen_snd_front_alsa_fini`, and `xen_snd_front_alsa_handle_cur_pos`.

## Control Flow
The XenBus state machine calls init on backend connection and fini on disconnect/removal. The event-channel interrupt path calls `xen_snd_front_alsa_handle_cur_pos` when the backend reports a new PCM position.

## Dependencies
The header relies on the event-channel type being visible to C files that include both ALSA and event-channel headers. It is lightweight to avoid pulling ALSA internals into all users.

## Integration Points
Implemented by `xen_snd_front_alsa.c`, called by `xen_snd_front.c` and `xen_snd_front_evtchnl.c`.

## Risks
The current-position callback assumes the event channel has a valid `substream` pointer, so callers must only invoke it while the stream is connected/open.

## Test/Build Signals
Compilation validates cross-file linkage. Runtime validation is ALSA period progress in response to backend `XENSND_EVT_CUR_POS` events.
