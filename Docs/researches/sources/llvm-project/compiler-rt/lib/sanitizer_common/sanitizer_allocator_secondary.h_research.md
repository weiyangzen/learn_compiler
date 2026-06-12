# Research: sources/llvm-project/compiler-rt/lib/sanitizer_common/sanitizer_allocator_secondary.h

## Purpose

This header implements the secondary sanitizer allocator for large or rare allocations that are not handled by primary size classes. It maps each allocation with mmap, stores a header before the user pointer, and tracks live chunks for lookup and iteration.

## Important APIs/Data Structures

`LargeMmapAllocatorPtrArrayStatic` provides a fixed 32K chunk table. `LargeMmapAllocatorPtrArrayDynamic` reserves space for up to 1M chunk entries and maps table blocks lazily. `DefaultLargeMmapAllocatorPtrArray` chooses static on 32-bit and dynamic otherwise. `LargeMmapAllocator<MapUnmapCallback, PtrArrayT, AddressSpaceViewTy>` exposes `Init`, `Allocate`, `Deallocate`, `TotalMemoryUsed`, `PointerIsMine`, `GetActuallyAllocatedSize`, `GetMetaData`, `GetBlockBegin`, `GetBlockBeginFastLocked`, `PrintStats`, forced locking, and `ForEachChunk`. Each allocation has a `Header` containing map base, map size, requested size, and chunk index.

## Control Flow

`Allocate` rounds size to pages, adds extra alignment space if needed, mmaps memory, aligns the returned address after a header page, fills the header, appends it to the chunk array under a spin mutex, updates stats, and notifies callbacks. `Deallocate` removes the header from the chunk array by swapping with the last entry, updates stats, notifies unmap, and unmaps the whole mapping. Pointer lookup scans or binary-searches the chunk table and returns the owning user block if the pointer falls within a mapping.

## Dependencies

The allocator depends on `MmapOrDieOnFatalError`, `UnmapOrDie`, `ReservedAddressRange`, `Sort`, `StaticSpinMutex`, `AllocatorStats`, map/unmap callbacks, address-space view helpers, and sanitizer math/check functions.

## Integration Points

Combined allocators use this as their large-allocation backend. It supports sanitizer allocator interface queries, metadata access, Darwin malloc-zone introspection through forced locking, and heap iteration through `ForEachChunk`.

## Risks

Chunk-table capacity is finite, and dynamic table reservation/mapping has its own failure modes. `GetBlockBegin` performs a cache-friendly linear scan unless callers use the locked fast path. Alignment assumptions require the returned user pointer to be page-aligned as well as request-aligned. Metadata availability is tied to the reserved header page.

## Test/Build Signals

Useful signals are large-allocation tests, over-aligned allocation tests, secondary ownership queries, deallocation and stats accounting tests, chunk iteration tests, and platform builds covering both static and dynamic pointer-array strategies.
