# Research: sources/gcc/libstdc++-v3/src/c++98/mt_allocator.cc

## Purpose
This file implements the internal pool machinery behind `__gnu_cxx::__mt_alloc`, with both single-threaded and multi-thread-aware allocation paths.

## Important APIs/Data Structures
- `__pool<false>` and `__pool<true>`
- `_M_initialize`, `_M_destroy`, `_M_reserve_block`, `_M_reclaim_block`, `_M_get_thread_id`
- Per-bin structures `_Bin_record`, `_Block_record`, `_Block_address`
- Thread freelist support via anonymous-namespace `__freelist`
- Thread key cleanup helper `::_M_destroy_thread_key`

## Control Flow
Core allocator flow:
1. `_M_initialize()` computes bin sizing from tuning parameters, builds a byte-size-to-bin map, allocates bin metadata, and optionally sets up per-thread freelists, used/free counters, and mutexes.
2. `_M_reserve_block()` maps a request size to a bin, then either draws blocks from the global pool, steals a batch into the current thread’s freelist, or allocates a fresh chunk and subdivides it.
3. `_M_reclaim_block()` returns a block to a freelist; in threaded mode it may rebalance excess per-thread free blocks back to the global pool and update reclaimed counters for ownership transfer.
4. `_M_get_thread_id()` lazily assigns or retrieves a thread ID using thread-specific storage, defaulting to global pool `0` when threading is inactive or exhausted.
5. `_M_destroy()` releases all chunks and metadata structures, with separate threaded and non-threaded cleanup shapes.

## Dependencies
- `<bits/c++config.h>`
- `<ext/concurrence.h>`
- `<ext/mt_allocator.h>`
- `<cstring>`
- `<stdint.h>`
- `__gthread_*` APIs when `__GTHREADS` is enabled

## Integration Points
- Backend implementation for the `__mt_alloc` extension allocator.
- Relies on tuning options exposed by allocator headers and on gthread primitives from the platform layer.

## Risks
- Complex concurrent ownership bookkeeping, including reclaimed counters and per-thread freelist headroom heuristics.
- Multiple legacy/compat initialization paths increase maintenance cost.
- Pointer arithmetic and chunk subdivision must remain aligned with allocator header expectations.

## Test/Build Signals
- Important coverage includes initialization under threaded and non-threaded builds, repeated allocate/free cycles, cross-thread frees, thread-ID exhaustion fallback, and cleanup correctness.
