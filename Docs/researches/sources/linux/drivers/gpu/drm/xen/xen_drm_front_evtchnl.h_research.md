# Research: sources/linux/drivers/gpu/drm/xen/xen_drm_front_evtchnl.h

## Purpose
Defines Xen DRM frontend event-channel state, channel types, pair layout, and the event-channel management API.

## Important APIs/Data Structures
`GENERIC_OP_EVT_CHNL` identifies connector zero as the channel for device-level operations. `enum xen_drm_front_evtchnl_state` tracks disconnected versus connected, and `enum xen_drm_front_evtchnl_type` distinguishes request and event pages. `struct xen_drm_front_evtchnl_pair` groups one request and one event channel.

## Control Flow
The header has no executable flow. State values are set in bulk when the backend connects, and request/event fields are used by IRQ handlers and request submission paths.

## Dependencies
It depends on Linux completions and Xen display/ring protocol headers. It references `struct xen_drm_front_info` through pointers supplied by the main frontend header.

## Integration Points
This is the shared contract among the Xenbus state machine, backend request code, and interrupt handlers. It defines the ring and event-page fields the main source reads when sending protocol operations.

## Risks
The union requires callers to use fields that match the channel type. Incorrect type handling could interpret a request ring as an event page or vice versa.

## Test/Build Signals
Compile-time structure layout must match the implementation. Runtime validation comes from successful channel creation, publication, IRQ handling, and teardown.
