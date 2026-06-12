# Research: sources/linux/drivers/gpu/drm/nouveau/nvif/event.c

## Purpose
Implements client-side NVIF event object creation and allow/block control.

## Important APIs/data structures
Exports `nvif_event_ctor_()`, `nvif_event_dtor()`, `nvif_event_allow()`, and `nvif_event_block()`. Uses `struct nvif_event`, `struct nvif_event_v0`, callback `nvif_event_func`, and event object methods `NVIF_EVENT_V0_ALLOW/BLOCK`.

## Control flow
Constructor fills version/wait fields, creates an `NVIF_CLASS_EVENT` object under a parent, and stores the callback. Allow/block methods no-op on unconstructed events; otherwise they invoke the corresponding event method and log failures.

## Dependencies
Depends on NVIF object construction, event class definitions, and logging helpers.

## Integration points
Used by connector HPD and head vblank wrappers, and generally by client code needing server-side event notifications.

## Risks
Event callback storage is local but delivery is server/back-end driven, so callback lifetime must exceed event lifetime. Blocking during fini must synchronize with pending notifications.

## Test/build signals
Test event creation, allow/block toggling, hotplug/vblank callback delivery, and object destruction while events are blocked.
