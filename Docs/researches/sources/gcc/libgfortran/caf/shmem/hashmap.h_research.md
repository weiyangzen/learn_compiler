# Research: sources/gcc/libgfortran/caf/shmem/hashmap.h

## Purpose
`hashmap.h` defines the shared hashmap abstraction used to associate `memid` values with shared-memory allocations and reference counts.

## Important APIs/data structures
- `memid` as `uint64_t`
- Shared state `hashmap_shared` with backing pointer, table size, and bit count
- Local handle `hashmap` with pointers to shared state, shared-memory mapping, and allocator
- Opaque search result `hashmap_search_result`
- Initialization, lookup, insertion/update, and refcount-adjustment APIs

## Control flow
The interface separates supervisor initialization from worker attachment. Callers look up a `memid`, inspect the returned search result through helper accessors, and then either reuse the entry or set a new one. Refcount increment/decrement is exposed explicitly because higher-level allocation logic needs lifetime tracking.

## Dependencies
- `allocator.h`
- Standard integer and boolean headers

## Integration points
Primarily included by `alloc.h`, making this header part of the coarray allocation path rather than a general-purpose container used everywhere.

## Risks
- Search results are offset-based views into mutable shared state, so callers must treat them as short-lived.
- The interface does not encode locking requirements; correctness depends on external discipline from `alloc.c`.

## Test/build signals
- The header’s correctness is exercised transitively by allocation tests more than by standalone compilation concerns.
