# Research: sources/linux/drivers/gpu/drm/nouveau/nvkm/subdev/gsp/rm/r535/nvrm/event.h

## Purpose
Defines r535 RM event allocation, notification control, and posted-event message payloads.

## Important APIs/data structures
`NV0005_ALLOC_PARAMETERS` describes kernel callback event allocation. `NV2080_CTRL_EVENT_SET_NOTIFICATION_PARAMS` configures notification delivery. `rpc_post_event_v17_00` carries asynchronous event callbacks from GSP-RM to the driver.

## Control flow
The header itself is declarative. At runtime, events are allocated under clients/resources, notifications are enabled through the control command, and posted events arrive on the GSP message queue.

## Dependencies
Depends on `nvrm/nvtypes.h`. Event dispatch also depends on the GSP message function IDs from `msgfn.h`.

## Integration points
`gsp.c` handles `NV_VGPU_MSG_EVENT_POST_EVENT` by decoding `rpc_post_event_v17_00`, locating the target client through `gsp->client_id`, and invoking matching `nvkm_gsp_event` callbacks.

## Risks
Event dispatch relies on handle low bits matching the local IDR lookup. Size validation must include `eventDataSize` to avoid malformed-message reads. Missing event objects are reported but cannot be recovered locally.

## Test/build signals
Build signal is event helper compilation. Runtime signals include hotplug/DP IRQ/event callbacks reaching registered Nouveau handlers and no "client/event not found" errors.
