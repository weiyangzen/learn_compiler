# Research: sources/linux/include/drm/drm_flip_work.h

## Purpose
`drm_flip_work.h` defines a small workqueue-backed utility for deferring cleanup until after a page flip or vblank.

## Important APIs/Data Structures
`drm_flip_func_t` is the callback type invoked for each queued value. `struct drm_flip_work` stores a debug name, callback, work item, queued list, committed list, and spinlock. APIs are `drm_flip_work_queue()`, `drm_flip_work_commit()`, `drm_flip_work_init()`, and `drm_flip_work_cleanup()`.

## Control Flow
Drivers initialize the flip work object, queue values such as framebuffer or buffer references, and call `drm_flip_work_commit()` when vblank/flip completion makes deferred cleanup safe. The committed list is processed in workqueue context by invoking the callback for each value.

## Dependencies
The header includes `linux/kfifo.h`, `linux/spinlock.h`, and `linux/workqueue.h`.

## Integration Points
It integrates with legacy page flip and vblank completion paths that must defer framebuffer or cursor BO unreference until hardware stops scanning out old memory.

## Risks
The API is thread-safe and commit can be called in atomic context, but callbacks run later in process/workqueue context. Callers must ensure queued values remain valid until the callback consumes them and must clean up outstanding work during driver teardown.

## Test/Build Signals
Tests should cover queue/commit ordering, multiple queued values, cleanup with pending work, atomic-context commit callers, and callback behavior under concurrent producers.
