# Research: sources/linux/sound/xen/xen_snd_front_evtchnl.c

## Purpose
This file creates, publishes, services, and frees Xen event-channel pairs for each paravirtual sound stream. One channel carries request/response traffic; the other carries asynchronous backend events.

## Important APIs/Data Structures
Exported APIs include `xen_snd_front_evtchnl_create_all`, `xen_snd_front_evtchnl_free_all`, `xen_snd_front_evtchnl_publish_all`, `xen_snd_front_evtchnl_flush`, `xen_snd_front_evtchnl_pair_set_connected`, and `xen_snd_front_evtchnl_pair_clear`. It operates on `struct xen_snd_front_evtchnl` and `struct xen_snd_front_evtchnl_pair` from the header.

## Control Flow
`evtchnl_alloc` sets up a shared page/ring, grants it to the backend, allocates an event channel port, binds it to an IRQ, and requests a threaded handler. `create_all` iterates parsed playback and capture streams and allocates request/event channels at each global stream index. `publish_all` writes ring references and event-channel ports into XenStore transactions, retrying on `-EAGAIN`. Request IRQs read backend responses, match the current request id, store response status or hw params, and complete waiters. Event IRQs read current-position events and forward them to ALSA. Freeing disconnects state, completes waiters with `-EIO`, unbinds IRQs, frees event channels, tears down rings, and clears memory.

## Dependencies
It depends on Xen events, grant table/ring setup, XenBus transactions, Xen sound protocol ring/event structures, and ALSA current-position handling.

## Integration Points
`xen_snd_front.c` uses `flush` for request submission and create/publish/free during XenBus state transitions. `xen_snd_front_alsa.c` stores substream pointers in event channels and receives position callbacks.

## Risks
The interrupt paths trust backend ring counters to be sane. Event id mismatches are skipped, which can desynchronize position events. Resource unwind after partial allocation must free both channels per stream. Connected state is protected by locks and must match ALSA stream lifetime.

## Test/Build Signals
Runtime signals include successful XenStore publication of `ring-ref`, `event-channel`, event ring refs, IRQ binding, response completions, and position events that advance ALSA pointers.
