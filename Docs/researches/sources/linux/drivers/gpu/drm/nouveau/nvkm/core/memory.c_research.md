# Research: sources/linux/drivers/gpu/drm/nouveau/nvkm/core/memory.c

## Purpose
Provides generic NVKM memory object helpers for target/page/addr/size queries, mapping, kmap access, and reference counting.

## Important APIs/data structures
Exports wrappers around `struct nvkm_memory_func`, including target/page/addr/size/map/rd32/wr32/dtor/kmap helpers and `nvkm_memory_ref()`/`nvkm_memory_unref()`. Uses `kref` for lifetime management.

## Control flow
Helper functions delegate to memory backend callbacks when present or provide defaults. Constructor initializes function pointer and reference count. Unref drops a kref and calls backend destructor before freeing the returned allocation.

## Dependencies
Depends on NVKM memory header, MM allocator for some backends, framebuffer/instmem subdevices, and VMM mapping types.

## Integration points
Base abstraction for GPU objects, firmware memory, BO/device memory, and VMM maps.

## Risks
Backends may return non-self pointers from destructors, so free ownership must match the callback contract. Missing callbacks can yield zeros or `-ENOSYS`, which callers must distinguish from valid address zero.

## Test/build signals
Tests should cover ref/unref, callback defaults, map failure propagation, kmap/ro32/wo32 access on real backends, and destructor ownership.
