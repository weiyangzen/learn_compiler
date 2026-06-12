# Research: sources/gcc/libsanitizer/sanitizer_common/sanitizer_allocator_primary32.h

## Purpose
This header implements the 32-bit primary size-class allocator used by sanitizer runtimes. It divides the address space into fixed-size regions, dedicates each region to a single size class, and serves/free-lists chunks through transfer batches.

## Important APIs/data structures
- `SizeClassAllocator32FlagMasks` defines optional behavior flags like random shuffling and separate batch classes.
- `SizeClassAllocator32<Params>` is the main template.
- `TransferBatch` is the batched free-list container used between local caches and allocator regions.
- `ByteMap possible_regions` records which size class owns each region, and `SizeClassInfo` stores the per-class free-list mutex and shuffle state.

## Control flow
`Init()` clears the region map and per-class state. `AllocateRegion()` mmaps a region for a class, `PopulateFreeList()` slices it into chunks, optionally shuffles them, and pushes them into `TransferBatch` objects. `AllocateBatch()` and `DeallocateBatch()` move batches between local caches and the global free lists, while helpers such as `PointerIsMine`, `GetBlockBegin`, and `GetMetaData` resolve chunk ownership from region arithmetic.

## Dependencies
This file must be included from `sanitizer_allocator.h` and depends on size-class maps, intrusive lists, byte maps, mapping helpers, and the matching local-cache template.

## Integration points
`sanitizer_allocator_internal.h` uses `SizeClassAllocator32<AP32>` as the primary backend for the internal runtime allocator. Other sanitizer allocators can also instantiate it with different `Params`.

## Risks
The allocator never releases space back to the OS, so long-lived fragmentation is handled purely within the reserved region model. Region exhaustion is permanent for a class until process exit, and the region/metadata arithmetic is dense enough that off-by-one bugs would be severe. Random shuffling improves hardening but complicates reproducibility.

## Test/build signals
This is header-only template code. The extensive comments describing region layout and batch behavior are effectively a test plan: region ownership, batch refill/drain, metadata placement, and exhaustion behavior should all be validated for any concrete instantiation.
