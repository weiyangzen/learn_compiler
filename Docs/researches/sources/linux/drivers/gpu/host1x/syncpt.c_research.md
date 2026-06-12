# Research: sources/linux/drivers/gpu/host1x/syncpt.c

## Purpose
Implements host1x syncpoint allocation, refcounting, min/max tracking, wait-base management, CPU increments, waits, save/restore, and reserved vblank syncpoint release.

## Important APIs/data structures
`host1x_syncpt_alloc/request/put/get*()`, `host1x_syncpt_id()`, `host1x_syncpt_incr_max()`, `host1x_syncpt_incr()`, `host1x_syncpt_wait()`, `host1x_syncpt_read*()`, `host1x_syncpt_init/deinit()`, `host1x_syncpt_save/restore()`, and count helpers operate on `struct host1x_syncpt` and `struct host1x_syncpt_base`.

## Control flow
Initialization allocates arrays, assigns IDs, reserves a NOP syncpoint and optional boot-time vblank syncpoints. Allocation finds an unreferenced syncpoint, optionally reserves a waitbase, names it, and initializes refcount. Max values track queued hardware increments; min values mirror hardware loads. Waits create syncpoint fences when immediate expiration fails. Save/restore coordinates PM state and protection assignment.

## Dependencies
Depends on hardware syncpoint ops, fences/interrupts, atomics, krefs, mutexes, tracepoints, and client flags from public host1x APIs.

## Integration points
Used by job submission for completion thresholds, by channel hardware for syncpoint ownership, by fence waits, by debug output, and by runtime PM.

## Risks
Wraparound threshold comparisons, min/max sanity, client-managed semantics, base allocation, and vblank reservation release must remain consistent. Locking around kref release and base freeing is important.

## Test/build signals
Runtime signals include correct waits, no min/max sanity errors, expected debugfs syncpoint values, and successful suspend/resume save/restore.
