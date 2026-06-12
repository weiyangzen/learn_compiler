# Research: sources/linux/sound/xen/xen_snd_front_evtchnl.h

## Purpose
This header defines the Xen sound frontend event-channel state model and APIs for allocating, publishing, flushing, connecting, and clearing channel pairs.

## Important APIs/Data Structures
`VSND_WAIT_BACK_MS` sets the backend response timeout. `enum xen_snd_front_evtchnl_state` distinguishes disconnected and connected channels. `enum xen_snd_front_evtchnl_type` distinguishes request and event channels. `struct xen_snd_front_evtchnl` stores grant ref, port, IRQ, stream index, IDs, locks, request ring/completion/response payloads, or event page/substream. `struct xen_snd_front_evtchnl_pair` groups request and event channels for one stream.

## Control Flow
Request channels serialize backend operations and complete a waiting caller. Event channels carry asynchronous current-position notifications into ALSA. Pair helpers toggle state and reset ID counters.

## Dependencies
It depends on `xen/interface/io/sndif.h` for sound protocol ring, request, response, and event types.

## Integration Points
Used by all Xen sound frontend layers: XenBus creates/publishes channels, ALSA binds substreams to event channels, and stream commands flush request channels.

## Risks
ID tracking is per channel; missed resets or backend event gaps can cause skipped events or unmatched responses. The union requires users to respect the channel type.

## Test/Build Signals
Compile checks protocol type availability. Runtime validation includes response timeout behavior, current-position delivery, and clean disconnect wakeups.
