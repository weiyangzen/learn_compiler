# Research: sources/linux/arch/powerpc/platforms/pseries/rtas-work-area.c

## Purpose
This file implements a shared allocator for RTAS work areas on pseries. It reserves RTAS-addressable memory early, provides a temporary early-boot fallback buffer, and later exposes blocking allocation/free helpers backed by a gen_pool plus a tiny descriptor mempool.

## Important APIs/Data Structures
- `rwa_state`: global allocator state containing the arena pointer, gen_pool, wait queue, descriptor mempool, and availability flag.
- Early path: `rtas_work_area_alloc_early()` / `rtas_work_area_free_early()`.
- Main path: `__rtas_work_area_alloc()` and `rtas_work_area_free()`.
- Setup helpers: `rtas_work_area_reserve_arena()` and `rtas_work_area_allocator_init()`.

## Control Flow
Very early boot calls `rtas_work_area_reserve_arena()` after RTAS instantiation to memblock-reserve a suitably aligned arena if relevant RTAS services are present. Until the allocator is fully initialized, allocation falls back to a single 4 KiB static buffer guarded by `early_work_area_in_use`. Later, `rtas_work_area_allocator_init()` creates the gen_pool and descriptor mempool, marks the allocator available, and subsequent allocations block in FIFO order on the wait queue until space is free. Freeing returns memory to the pool and wakes waiters.

## Dependencies
It depends on memblock, genalloc, mempool, wait queues, RTAS service discovery, and pseries initcall ordering. Callers come from multiple RTAS users in this directory, notably system-parameter and VPD retrieval code.

## Integration Points
The public allocator APIs are the shared RTAS scratch-buffer mechanism for other pseries firmware interfaces. The early arena reservation hook must be invoked from broader pseries boot code before normal slab initialization completes.

## Risks
The allocator intentionally serializes allocations to prevent starvation of large requests, which is correct but can create contention under heavy RTAS use. Requests larger than `RTAS_WORK_AREA_MAX_ALLOC_SZ` only warn and can block forever if wrapper checks are bypassed. The early path supports only one concurrent user by design.

## Test/Build Signals
`machine_arch_initcall(pseries, rtas_work_area_allocator_init)` is the main build-time registration signal. Runtime diagnostics include a debug log describing the arena range and warning assertions on misuse of the early buffer. Validation is indirect: other RTAS consumers succeed without memory-allocation or addressability failures.
