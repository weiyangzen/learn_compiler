# Research: sources/llvm-project/compiler-rt/lib/sanitizer_common/sanitizer_addrhashmap.h

## Purpose
Implements a concurrent address-keyed hash map template for sanitizer runtimes.

## Important APIs/Data Structures
Defines template `AddrHashMap<T, kSize>`, nested `Cell`, `AddBucket`, `Bucket`, and RAII `Handle`. Public APIs include constructors for lookup/create/remove handles, `operator->`, dereference operators, `created`, `exists`, and `ForEach`.

## Control Flow
The map allocates a fixed bucket table with `MmapOrDie`. Lookup first tries embedded bucket cells lock-free, then additional cells under read lock, and finally takes the bucket write lock to recheck and create/remove. Creation uses an embedded free cell or allocates/grows an `AddBucket` with `InternalAlloc`. Handle destruction publishes inserted keys with release ordering, removes keys, compacts cells, and unlocks the relevant lock.

## Dependencies
Depends on sanitizer common primitives, mutex/read locks, atomics, and internal allocator APIs.

## Integration Points
Used by sanitizer runtimes needing concurrent `uptr` to POD mappings, such as metadata maps. The handle API encodes lock lifetime and access mode.

## Risks
`T` must be POD and callers must respect access guarantees; `ForEach` protects map structure but not value races. Additional buckets are not freed when emptied. Incorrect handle lifetime can hold locks longer than expected. The hash function is simple and `kSize` choice affects contention.

## Test/Build Signals
Sanitizer_common unit tests for address hash maps, if enabled, are the main direct signal. Runtime stress tests with concurrent create/remove/lookup are important because correctness depends on atomics and lock transitions.

