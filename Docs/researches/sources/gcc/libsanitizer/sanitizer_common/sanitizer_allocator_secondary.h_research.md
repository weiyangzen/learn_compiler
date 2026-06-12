# Research: sources/gcc/libsanitizer/sanitizer_common/sanitizer_allocator_secondary.h

## Purpose
Defines the large-allocation secondary allocator used when size-class allocators are not appropriate. It handles page-granular mmap-backed chunks, tracks them for ownership queries and iteration, and exposes statistics and locking hooks needed by sanitizer runtimes.

## Important APIs/Data Structures
- `LargeMmapAllocatorPtrArrayStatic`: fixed in-object chunk pointer array for constrained environments, capped at `1 << 15` chunks.
- `LargeMmapAllocatorPtrArrayDynamic`: reserved-address-range-backed pointer storage for up to `1 << 20` chunks, growing in blocks of `1 << 14`.
- `DefaultLargeMmapAllocatorPtrArray`: selects static vs dynamic storage by word size.
- `LargeMmapAllocator<MapUnmapCallback, PtrArrayT, AddressSpaceViewTy>`: primary template implementing the secondary allocator.
- `LargeMmapAllocator::Header`: per-chunk metadata stored in the guard page immediately before the user pointer, containing `map_beg`, `map_size`, `size`, and `chunk_idx`.
- Internal `Stats` struct: counts allocations/frees and bucketizes by `MostSignificantSetBitIndex(map_size)`.

## Control Flow
Initialization zeroes state and caches page size. `Allocate` rounds the request up to a page-aligned mapping plus one metadata page, optionally adds slack for larger alignments, mmaps the region, computes an aligned user pointer inside it, stores a `Header`, then under `mutex_` appends the chunk to the pointer array and updates stats. `Deallocate` looks up the header, removes the entry from the chunk array by swap-with-last under lock, updates counters, then invokes the callback and unmaps the whole region. Ownership queries use either linear scan (`GetBlockBegin`) or a lock-required sorted binary-search path (`GetBlockBeginFastLocked`). `ForEachChunk` requires the allocator to already be locked and iterates over a sorted stable snapshot with consistency checks.

## Dependencies
- Must be included from `sanitizer_allocator.h`; it relies on surrounding allocator declarations such as `ForEachChunkCallback` and `NoOpMapUnmapCallback`.
- Uses `ReservedAddressRange`, `MmapOrDieOnFatalError`, `UnmapOrDie`, `RoundUpTo`, `MostSignificantSetBitIndex`, `Sort`, `SpinMutexLock`, and sanitizer assertion macros from `sanitizer_common`.
- Uses `AllocatorStats` from allocator stats support to update per-thread/global allocation counters.

## Integration Points
This allocator is the fallback path for large or infrequent allocations that bypass primary size-class allocators. It also exposes Darwin malloc-zone-oriented `ForceLock` and `ForceUnlock` hooks and chunk iteration support, making it part of allocator introspection and debugging flows.

## Risks
- `GetBlockBegin` is O(number of chunks); heavy use without the fast locked path can become expensive.
- Metadata lives in the page before the user pointer, so corruption near chunk boundaries can break deallocation and ownership queries.
- The swap-with-last removal requires `chunk_idx` integrity; any stale or corrupted header can break chunk bookkeeping.
- `LargeMmapAllocatorPtrArrayDynamic::n_reserved_` depends on zero-initialized state from `Init`; using `InitLinkerInitialized` without prior zeroing would be unsafe for a non-linker-zeroed object.

## Test/Build Signals
Useful signals are allocator tests covering aligned large allocations, ownership checks, and large-chunk iteration, plus sanitizer runtime builds on both 32-bit and 64-bit targets to exercise the static and dynamic pointer-array variants.
