# Research: sources/linux/drivers/gpu/drm/panthor/panthor_heap.c

## Purpose
Implements per-VM tiler heap pools and heap contexts used by CSF firmware/userspace tiler allocations. It allocates GPU heap context memory, initial and growth chunks, returns unused chunks, destroys heaps, and accounts heap memory.

## Important APIs and Data Structures
Private structures include `panthor_heap_chunk_header`, `panthor_heap_chunk`, `panthor_heap`, and `panthor_heap_pool`. Public APIs are heap create/destroy, pool create/destroy/get/put/size, heap grow, and return chunk. Heap contexts are fixed-size opaque GPU structures aligned to the GPU L2 cache line size. Pools hold up to `MAX_HEAPS_PER_POOL` entries in an xarray.

## Control Flow
Pool creation allocates a GPU-context kernel BO sized for all possible heap contexts, vmaps it, stores a weak VM pointer, and initializes refs/locks/xarray/accounting. Heap creation validates initial count, max count, and chunk size, takes a VM ref, allocates initial chunks, stores the first chunk VA, allocates an xarray id, zeroes the corresponding GPU heap context, and returns context/chunk VAs. Chunk allocation creates a kernel BO mapped no-exec in the VM, zeroes its header, optionally links initial chunks via the `next` pointer, inserts it into the heap list, and increments pool size. Grow validates the heap by context VA, checks target in-flight and max chunk limits, allocates a new chunk, and returns encoded chunk VA plus size. Return chunk removes a previously allocated chunk that firmware did not consume.

## Dependencies
Depends on Panthor GEM kernel BO creation/vmap/destroy, Panthor VM page/mapping behavior, DRM print helpers, register macros for L2 cache line size, xarray, kref, rwsem, mutex, and atomic accounting.

## Integration Points
`panthor_drv.c` exposes heap create/destroy ioctls and packs VM id plus heap id into userspace handles. Scheduler/firmware paths can call grow/return when FW reports tiler OOM/resource needs. VM code owns heap pools per VM and reports heap sizes to fdinfo through `panthor_heap_pool_size()`.

## Risks
Heap context id is derived from GPU VA offset, so context stride and base VA calculations must remain exact. Pool destruction sets `pool->vm = NULL` under write lock to block new heap creation while references drain. `panthor_heap_grow()` can block in kernel BO allocation despite a FIXME noting firmware would prefer non-blocking failure. Chunk list and count require heap mutex; pool xarray requires rwsem. Encoded chunk VA uses upper address bits plus page-count low bits and must match firmware expectations.

## Test and Build Signals
Build requires GEM and VM helpers. Runtime signals include successful tiler heap create/destroy ioctls, correct heap growth on tiler OOM, fdinfo heap memory accounting, and no faults from stale contexts after pool destruction except expected GPU faults for invalid use.
