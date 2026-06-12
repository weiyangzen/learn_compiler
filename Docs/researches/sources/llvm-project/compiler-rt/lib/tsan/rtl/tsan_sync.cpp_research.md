# Research: sources/llvm-project/compiler-rt/lib/tsan/rtl/tsan_sync.cpp

## Purpose
This file implements metadata storage for heap blocks and synchronization variables. It initializes/reset sync objects, maps application addresses to metadata, moves metadata with memory, and flushes allocator caches.

## Important APIs/data structures
Important APIs include `SyncVar::Init`, `SyncVar::Reset`, `MetaMap::AllocBlock`, `FreeBlock`, `FreeRange`, `ResetRange`, `ResetClocks`, `GetBlock`, `GetSync`, `MoveMemory`, `OnProcIdle`, and `GetMemoryStats`. Key structures are `SyncVar`, `MBlock`, `MetaMap`, dense slab allocators, and meta-shadow words tagged with block or sync flags.

## Control flow
Allocating a heap block stores a tagged block index in meta shadow. Creating a sync object walks the per-address metadata chain, allocates a `SyncVar` if missing, initializes it, and links it with an atomic compare-exchange. Freeing a range clears metadata entries, frees block and sync descriptors, and optionally resets clocks. `ResetRange` uses a best-effort page probing strategy for huge ranges before remapping meta shadow to zero. `MoveMemory` copies metadata cells in overlap-safe direction and adjusts sync object addresses.

## Dependencies
It depends on TSan runtime context, memory allocation, dense slab allocators, shadow/meta mapping helpers, vector clocks, and sanitizer placement new.

## Integration points
Allocator interceptors use block metadata for heap report locations. Mutex/atomic interceptors use `GetSyncOrCreate` and `GetSyncIfExists`. Report generation reads heap block metadata and mutex creation stack IDs. Reset logic is used by runtime reset and memory unmapping paths.

## Risks
The metadata word is shared by block and sync chains, so tag bits and allocation indices must never collide. `GetSync` requires a locked thread slot when creating objects. `MoveMemory` currently requires `kMetaShadowCell` alignment, enforced only by debug checks. Resetting clocks is unsynchronized and must run only when no other threads access sync objects.

## Test/build signals
`tsan_sync_test.cpp` validates block, range, sync, move, and reset behavior. Allocation and mutex RTL tests indirectly cover metadata paths. Memory stats can reveal leaks in dense slab allocator usage.
