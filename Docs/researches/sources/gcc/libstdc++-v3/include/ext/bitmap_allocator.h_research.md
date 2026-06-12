# Research: sources/gcc/libstdc++-v3/include/ext/bitmap_allocator.h

## Purpose
This header implements `__gnu_cxx::bitmap_allocator`, an allocator optimized for repeated single-object allocations by tracking free slots with bitmaps inside pooled blocks. It also contains a secondary `free_list` used to recycle whole pooled chunks.

## Important APIs/Data Structures
- `__detail::__mini_vector<_Tp>`: a minimal POD-only vector used internally for metadata storage.
- `__detail::_Ffit_finder<_Tp>`: scans block metadata to find the first bitmap with a free slot.
- `__detail::_Bitmap_counter<_Tp>`: walks bitmap words and remembers the last allocation position.
- `free_list`: manages recycled whole-memory chunks returned by empty pools.
- `bitmap_allocator<_Tp>`: public allocator type.
- Static allocator state:
  - `_S_mem_blocks`: vector of block ranges.
  - `_S_block_size`: exponentially growing pool-block size.
  - `_S_last_request`: cursor for fast allocation.
  - `_S_last_dealloc_index`: hint for fast deallocation.
  - `_S_mut`: global mutex when threads are enabled.

## Control Flow
- Whole-block management lives in `free_list`. `_M_get(size)` fetches a suitably sized block from the free list or upstream allocation; `_M_insert` returns whole chunks to the free list and `_M_validate` keeps the free list bounded and sorted.
- `bitmap_allocator::allocate(n)` takes three paths:
  - `n == 1`: use the bitmap pool fast path.
  - `n > 1`: bypass pooling and allocate directly with `operator new`.
  - over-aligned types: bypass the pool and use aligned new/delete.
- `_M_allocate_single_object()` first tries `_S_last_request`, advancing through bitmap words until it finds a nonzero bitmap word. If that fails, it runs first-fit over `_S_mem_blocks`. If no block has free bits, `_S_refill_pool()` obtains a new larger chunk, initializes its bitmap words to all-free, and retries.
- On success, allocation clears one bit, computes the object address from bitmap position, and increments the per-block use counter stored in the block header.
- `_M_deallocate_single_object()` finds the owning block, restores the bit, decrements the use counter, and when a pool block becomes empty it returns the whole chunk to `free_list`, erases the metadata entry, shrinks `_S_block_size`, and repairs allocation/deallocation cursors.

## Dependencies
- `<ext/concurrence.h>` for `__mutex` and `__scoped_lock`.
- `<debug/debug.h>` for internal assertions.
- `<bits/new_throw.h>`, `<new>`, `<bits/move.h>`, and utility/function helpers.
- Builtin bit scan via `__builtin_ctzl`.

## Integration Points
- Exposed as a GNU extension allocator that containers can instantiate through normal allocator hooks.
- Shares the allocator interface shape expected by generic libstdc++ containers, including `rebind`, `construct`, `destroy`, and equality operators.
- Depends on the concurrency wrapper rather than raw pthread-style interfaces, keeping it aligned with libstdc++ threading abstractions.

## Risks
- The allocator is highly stateful and uses global static storage per instantiated type, which makes behavior cross-container and cross-module coupled.
- The file admits that `__mini_vector` intentionally leaks its own backing storage; that is acceptable only because it stores process-lifetime metadata.
- Deallocation correctness relies on locating the owning block and computing exact bitmap positions. Metadata corruption here can poison the entire pool.
- The `_S_block_size` growth/shrink logic and empty-block reclamation are subtle and can create fragmentation or reuse bugs if changed carelessly.
- Thread safety is coarse-grained: one static mutex per type serializes pooled operations.

## Test/Build Signals
- The allocator has explicit fast paths for `n == 1`; tests should distinguish single-object and multi-object allocation patterns.
- Threaded behavior depends on `__GTHREADS`; build coverage should include threaded and non-threaded configurations.
- Over-aligned types bypass the bitmap pool when aligned new is available, so alignment-sensitive tests are relevant.
- `_GLIBCXX_DEBUG_ASSERT` checks provide a strong debug-build signal for metadata consistency.
