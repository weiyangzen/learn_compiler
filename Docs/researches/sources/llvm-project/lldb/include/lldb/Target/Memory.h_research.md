# Research: sources/llvm-project/lldb/include/lldb/Target/Memory.h

## Purpose
`Memory.h` declares process memory caches used to avoid repeated target memory reads and allocations. It includes a read cache for live-process memory and an allocation cache for reusing target memory blocks.

## Important APIs/Data Structures
`MemoryCache` stores an L1 variable-sized block map, an L2 fixed-size cache-line map, invalid ranges, a process reference, and an L2 line size. Its APIs include `Clear`, `Flush`, `Read`, `GetMemoryCacheLineSize`, invalid-range add/remove, and `AddL1CacheData` overloads.

`AllocatedBlock` represents a process allocation divided into chunks, with range, permissions, chunk size, free blocks, and reserved blocks. It supports `ReserveBlock`, `FreeBlock`, and range/permission accessors.

`AllocatedMemoryCache` maps permissions to allocated blocks and provides `AllocateMemory`, `DeallocateMemory`, `IsInCache`, `Clear`, and `AllocatePage`.

## Control Flow
Memory reads first consult cached data, using L1 for exact containing chunks and L2 for fixed-size target reads through `GetL2CacheLine` on misses. Invalid ranges prevent reuse of stale or known-bad memory. Allocation requests reuse chunks from cached target pages when possible and allocate new pages through the owning process when needed.

## Dependencies
The header depends on `RangeMap`, LLDB private declarations, and standard `map`, `mutex`, and `vector`.

## Integration Points
These caches sit under `Process` memory reads and expression/function-call support that needs temporary target memory. Platform default cache-line size can influence `MemoryCache`.

## Risks
Stale memory cache entries are dangerous across process resumes, writes, or unmapped regions. Invalid range management must be exact enough to prevent failed reads from poisoning unrelated ranges. Allocation-cache permission grouping must not hand out memory with insufficient permissions.

## Test/Build Signals
Tests should cover cached reads, flush behavior, invalid range add/remove, L1 injection, allocation/free reuse, permission separation, and cache clearing with and without target deallocation.
