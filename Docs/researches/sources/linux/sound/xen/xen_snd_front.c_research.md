# Research: sources/linux/sound/xen/xen_snd_front.c

## Purpose
This file is the XenBus frontend and backend-command layer for the Xen paravirtual sound driver. It sends stream operations to the backend and drives the frontend lifecycle through XenBus state changes.

## Important APIs/Data Structures
Exported stream APIs are `xen_snd_front_stream_query_hw_param`, `xen_snd_front_stream_prepare`, `xen_snd_front_stream_close`, `xen_snd_front_stream_write`, `xen_snd_front_stream_read`, and `xen_snd_front_stream_trigger`. They operate on `struct xen_snd_front_evtchnl` request rings and protocol requests such as `XENSND_OP_OPEN`, `READ`, `WRITE`, `TRIGGER`, and `HW_PARAM_QUERY`. The XenBus driver is `xen_driver`.

## Control Flow
Each stream command serializes through `req_io_lock`, fills the next shared-ring request under `ring_io_lock`, flushes the ring, and waits up to `VSND_WAIT_BACK_MS` for a response completion. Probe allocates `xen_snd_front_info` and enters `XenbusStateInitialising`. Backend `InitWait` triggers XenStore config parsing, event-channel creation, and publication, then moves to `Initialised`. Backend `Connected` initializes ALSA and moves the frontend to `Connected`. Closing or unexpected backend reset disconnects and frees ALSA/event-channel resources.

## Dependencies
It depends on Xen domain detection, XenBus, Xen page size definitions, Xen sound protocol definitions, shared-buffer helpers, the config parser, event-channel layer, and ALSA layer.

## Integration Points
`xen_snd_front_alsa.c` calls the exported stream operations from PCM callbacks. `xen_snd_front_evtchnl.c` completes responses and publishes channels. `xen_snd_front_cfg.c` supplies card/stream topology.

## Risks
Backend response timeout returns `-ETIMEDOUT` and can stall ALSA operations. The driver only supports `XEN_PAGE_SIZE == PAGE_SIZE`. Remove manually polls backend state because normal XenBus callbacks are unavailable during removal.

## Test/Build Signals
Build requires Xen frontend support. Runtime signals include module init in a Xen PV-capable guest, XenBus state transitions to `Connected`, successful `HW_PARAM_QUERY`, and stream open/read/write/trigger responses.
