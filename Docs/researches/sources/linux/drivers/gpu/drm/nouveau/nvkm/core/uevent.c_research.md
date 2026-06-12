# Research: sources/linux/drivers/gpu/drm/nouveau/nvkm/core/uevent.c

## Purpose
Implements server-side user event objects that bridge NVKM events to NVIF client callbacks.

## Important APIs/data structures
Exports `nvkm_uevent_new()` and `nvkm_uevent_add()`. Internal `struct nvkm_uevent` embeds `nvkm_object`, parent object, callback, wait flag, `nvkm_event_ntfy`, and atomic allowed state.

## Control flow
Constructor validates `nvif_event_args`, creates the uevent object, records wait policy, then asks the parent object to attach it to a concrete event source. Allow/block methods toggle the notification and atomic state. Init restores allow state after resume; fini blocks notifications. Notify calls a per-event callback or the client's generic event callback.

## Dependencies
Depends on NVKM event infrastructure, client event callback, parent object `uevent` callback, and NVIF event method ABI.

## Integration points
Receives client-side events created by `nvif_event.c` and connects them to connector/head or other NVKM event sources.

## Risks
Allowed state must survive init/fini without delivering events while blocked. Parent `uevent` callback owns validation of event-specific payload data. Double `nvkm_uevent_add()` is rejected with `-EBUSY`.

## Test/build signals
Tests should cover allow/block methods, suspend/resume re-allow, event callback delivery, constructor validation, and deletion while blocked.
