# Research: sources/linux/include/xen/interface/io/sndif.h

## Purpose
This header defines the Xen paravirtual sound-device protocol. It covers version negotiation, virtual sound card/PCM stream configuration, stream request/response rings, shared audio buffers, volume/mute controls, hardware-parameter queries, triggers, and asynchronous current-position events.

## Important APIs/Data Structures
Important constants include `XENSND_PROTOCOL_VERSION`, PCM format IDs and strings, operation codes `XENSND_OP_*`, trigger codes, event code `XENSND_EVT_CUR_POS`, and XenStore field names. Request payloads include `xensnd_open_req`, `xensnd_rw_req`, `xensnd_trigger_req`, and `xensnd_query_hw_param`. Shared buffers use `struct xensnd_page_directory`. Ring packets are `xensnd_req`, `xensnd_resp`, and `xensnd_evt`; `DEFINE_RING_TYPES(xen_sndif, ...)` creates the request ring. `struct xensnd_event_page` and `XENSND_IN_RING_*` macros define event delivery.

## Control Flow
Backend advertises supported protocol versions and stream capabilities in XenStore. Frontend publishes per-stream ring and event transport parameters, then sends open with PCM parameters and a grant-backed buffer directory. Read/write, volume, mute, trigger, and hardware-parameter queries are asynchronous requests with echoed IDs. Backend sends current-position events on the separate event page when requested period size is nonzero.

## Dependencies
It includes `ring.h` and `grant_table.h`, and relies on XenBus/XenStore state transitions, event channels, and `XEN_PAGE_SIZE` semantics.

## Integration Points
It integrates with guest audio frameworks, backend mixers/devices, grant-table buffer sharing, XenStore capability inheritance from card to device to stream, and ring notification hold-off.

## Risks
PCM capability subsets must be consistent across hierarchy levels. Shared-buffer offsets and lengths are reused for audio, volume, and mute data, so range validation is essential. Grant reference 0 is treated as invalid by convention. Recovery after backend failure may leave frontend in reconfiguring until clients exit.

## Test/Build Signals
Build signals include 64-byte packet layouts and ring macro generation. Runtime tests should cover open/close, playback write, capture read, volume/mute buffers, trigger transitions, hardware-parameter narrowing, period events, page-directory chaining, and recovery state transitions.
