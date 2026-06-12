# Research: sources/linux/drivers/gpu/drm/nouveau/nvkm/core/event.c

## Purpose
Implements NVKM internal event notification lists, block/allow controls, and event delivery.

## Important APIs/data structures
Important APIs include event construction/destruction, notification add/delete, block/allow, and send paths. Data structures include `struct nvkm_event`, `struct nvkm_event_ntfy`, per-index notification lists, spinlocks, and work/callback state from `core/event.h`.

## Control flow
Events maintain lists of notifiers keyed by event index/bits. Adding a notifier links it into the event under lock with initial block/wait policy. Allow/block toggles notification state and can call backend callbacks. Send paths iterate matching notifiers and invoke their registered callbacks.

## Dependencies
Depends on NVKM core event definitions, locking primitives, and parent subdevice/object code using events.

## Integration points
Backs user events through `nvkm/core/uevent.c` and hardware event sources such as HPD/vblank/engine notifications.

## Risks
Concurrency is the primary risk: notifier removal must not race with event send, and block/allow state must reflect suspend/resume policy. Callback failures or long callbacks can affect event delivery timing.

## Test/build signals
Tests should cover add/delete during event traffic, block/allow transitions, multi-bit event matching, and user-event delivery through NVIF.
