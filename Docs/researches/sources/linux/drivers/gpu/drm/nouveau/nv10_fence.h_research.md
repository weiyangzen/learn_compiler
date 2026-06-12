# Research: sources/linux/drivers/gpu/drm/nouveau/nv10_fence.h

## Purpose
Shares NV10-family fence structures and helper declarations across NV10, NV17, and NV50 fence backends.

## Important APIs/data structures
`struct nv10_fence_chan` embeds the common fence channel and an NVIF semaphore object. `struct nv10_fence_priv` embeds common fence private state, a spinlock, a sequence counter, and a pinned BO pointer. Declarations expose emit/read/context/destructor helpers and NV17 sync/resume/create helpers.

## Control flow
Derived backends construct a channel fence context, optionally create a context-DMA semaphore object, then reuse `nv10_fence_emit()`/`read()` and override sync where supported.

## Dependencies
Includes common fence and BO headers; also depends on NVIF object lifetime for `sema`.

## Integration points
Included by `nv10_fence.c`, `nv17_fence.c`, and `nv50_fence.c`.

## Risks
Shared private fields are used differently by base and derived backends. The destructor assumes BO ownership when present, so creation paths must either initialize it correctly or tolerate NULL cleanup.

## Test/build signals
Compile failures indicate signature drift between the three fence files. Runtime signals are semaphore object construction and shared BO sequence persistence across resume.
