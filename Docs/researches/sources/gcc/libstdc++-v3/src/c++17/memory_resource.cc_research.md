# Research: sources/gcc/libstdc++-v3/src/c++17/memory_resource.cc

## Purpose
This file implements libstdc++’s C++17 polymorphic memory-resource runtime: global default resource management, `new_delete_resource`, `null_memory_resource`, `monotonic_buffer_resource`, `unsynchronized_pool_resource`, and `synchronized_pool_resource`.

## Important APIs/data structures
- Global resource singletons:
  `newdel_res_t`, `null_res_t`, `default_res`, and the API functions `new_delete_resource`, `null_memory_resource`, `set_default_resource`, `get_default_resource`.
- `aligned_size<N>` packs allocation size and alignment into one word for chunk metadata.
- `monotonic_buffer_resource::_Chunk` tracks upstream-allocated blocks in a linked list and frees them during release/destruction.
- Pooling support types:
  `bitset` tracks free/used blocks within a chunk.
  `chunk : bitset` represents one pool chunk and knows how to reserve/release blocks.
  `big_block` records unpooled oversized allocations.
  `__pool_resource::_Pool` manages chunks for a single block size.
  `__pool_resource` owns pool options, pool allocation logic, and unpooled big-block tracking shared by sync/unsync frontends.
- `synchronized_pool_resource::_TPools` is a per-thread or shared node containing one array of pools plus linked-list hooks for thread-local management.

## Control flow
Startup logic creates constant-initialized singleton resources where possible. `set_default_resource` atomically swaps the process-wide default resource, using a raw pointer, lock-free atomic, or mutex-backed wrapper depending on threading/atomic capabilities.

`monotonic_buffer_resource` grows by calling `_M_new_buffer`, which asks `_Chunk::allocate` for an upstream block large enough for user storage plus trailing metadata rounded to 64-byte alignment. `release()` walks the linked chunk list and returns every buffer upstream in LIFO order.

Pool resources work by first normalizing `pool_options` via `munge_options`, selecting supported pool sizes from `pool_sizes`, and allocating an array of `_Pool` objects. Each `_Pool` holds same-sized `chunk`s. On allocation, it tries existing chunks, replenishes from upstream when full, and doubles chunk block counts up to configured limits. Oversized allocations bypass pools and are tracked in `_M_unpooled` as `big_block`s.

`unsynchronized_pool_resource` is straightforward: allocate finds a matching pool by rounded block size or falls back to unpooled allocation; deallocate tries the same pool and otherwise deallocates from `_M_unpooled`; `release` frees all pooled and unpooled memory and resets state.

`synchronized_pool_resource` adds thread-aware structure:
- a shared `_TPools` node always exists for orphaned/shared chunks;
- active threads lazily allocate their own `_TPools` and store them in a thread-specific key;
- allocation first tries the caller’s thread-local pool under a shared lock, then upgrades to an exclusive lock to replenish or create pools;
- deallocation first tries the caller’s own pool, then under exclusive lock scans all `_TPools` for cross-thread frees;
- thread exit triggers `destroy_TPools`, which moves non-empty chunks into the shared node before destroying the exiting thread’s pool set.

## Dependencies
- Standard headers: `<memory_resource>`, `<algorithm>`, `<atomic>`, `<bit>`, `<new>`.
- Internal helpers: `<bits/move.h>` and, when needed, `<bits/std_mutex.h>`.
- Threading hooks depend on `_GLIBCXX_HAS_GTHREADS`, `shared_mutex`, thread-specific storage APIs, and atomic lock-freedom.

## Integration points
- Provides the concrete implementation behind the standard `<memory_resource>` API used by `std::pmr` containers and allocators.
- Uses upstream `memory_resource` objects recursively: pool resources allocate metadata arrays, chunks, and big blocks from `upstream_resource()`.
- Thread-exit cleanup is integrated through gthread TLS destructors.

## Risks
- This file contains custom allocators, packed metadata, placement-new, and manual lifetime management across several representations; memory corruption bugs would likely be difficult to localize.
- Synchronization behavior varies by build configuration: lock-free atomics, mutex-backed default resource, and thread-aware pools all have different contention and correctness properties.
- Cross-thread deallocation in `synchronized_pool_resource` currently falls back to scanning all thread pools and includes a TODO for deferred-return optimization, so scalability and corner-case behavior are sensitive.
- Pool size rounding and alignment logic are subtle; incorrect `choose_block_size` or pool-size tables would break alignment guarantees.

## Test/build signals
- The file is rich in `__glibcxx_assert` checks for block ownership, chunk ordering, empty-state assumptions, and constructor/destructor protocols.
- Behavior changes under `_GLIBCXX_HAS_GTHREADS`, `ATOMIC_POINTER_LOCK_FREE`, and constant-initialization availability, so build coverage should include both threaded and non-threaded configurations.
- Comments document invariants such as chunk ordering, orphaned-chunk handling, and why specific pool-size sequences are required for alignment safety.
