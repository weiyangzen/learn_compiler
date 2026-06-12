# Research: sources/llvm-project/lldb/source/Target/Memory.cpp

## Purpose
Implements target memory caching and a process-backed allocation cache used for repeated inferior memory reads and small allocations.

## Important APIs/data structures
`MemoryCache` has L1 arbitrary block cache, L2 fixed cache-line cache, invalid ranges, process reference, and recursive mutex. `AllocatedBlock` tracks reserved/free subranges inside one allocated page range. `AllocatedMemoryCache` groups allocated blocks by permissions.

## Control flow
`MemoryCache::Read` rejects invalid starting ranges, checks for an L1 block containing the full read, directly reads and L1-caches large requests, or fetches one/two L2 cache lines for small reads. `Flush` removes intersecting L1 blocks and affected L2 lines. Allocation first tries existing permission-compatible blocks, then allocates page-rounded memory from the process and reserves chunk-aligned subblocks. Deallocation returns a subblock to the owning block.

## Dependencies
Uses `Process::ReadMemoryFromInferior`, `DoAllocateMemory`, `DoDeallocateMemory`, `DataBufferHeap`, range maps, process logging, and permission helpers.

## Integration points
Used by target memory reads, expression/materialization allocation, inferior calls, and any code requesting cached process memory.

## Risks
Invalid-range overlap checking is incomplete and documented with FIXME comments. L2 cache-line size comes from process settings and changes only on clear. `AllocatedBlock` asserts page size is larger than chunk size.

## Test/build signals
Signals include memory cache hit/flush tests, invalid-range read tests, cross-cache-line reads, allocation/deallocation tests, and process memory permission tests.
