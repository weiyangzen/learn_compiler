# Research: sources/linux/drivers/gpu/drm/nouveau/nv10_fence.c

## Purpose
Implements the NV10-era fence backend based on the NV06E reference register.

## Important APIs/data structures
Exports `nv10_fence_emit()`, `nv10_fence_read()`, `nv10_fence_context_del()`, `nv10_fence_destroy()`, and `nv10_fence_create()`. Uses `struct nv10_fence_chan` and `struct nv10_fence_priv` declared in `nv10_fence.h`.

## Control flow
Creation allocates fence private state, initializes a spinlock, and registers common context callbacks. Context creation installs emit/read/sync operations. Emit pushes `NV06E_SET_REFERENCE` with the fence sequence; read returns `NV06E_REFERENCE` from the channel user object. Sync remains unsupported for this base backend.

## Dependencies
Depends on Nouveau push macros, common fence code, NVIF user-object register reads, and class `cl006e` definitions.

## Integration points
Used directly for NV10-class chips and as a shared base for NV17/NV50 fence implementations that add semaphore synchronization.

## Risks
`nv10_fence_destroy()` unpins/deletes `priv->bo` even though base NV10 create does not allocate it; derived backends rely on the same destructor after allocating the BO. Sync callers must handle `-ENODEV`.

## Test/build signals
Build verifies NV06E class macros. Runtime testing should cover fence emit/read progress, channel context lifetime, and derived backend destruction paths.
