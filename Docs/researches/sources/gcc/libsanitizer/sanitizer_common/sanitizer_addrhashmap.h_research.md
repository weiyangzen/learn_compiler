# Research: sources/gcc/libsanitizer/sanitizer_common/sanitizer_addrhashmap.h

## Purpose
This header implements a concurrent `uptr -> T` hashmap template for sanitizer runtimes. It is designed for low-level runtime use where allocation and locking behavior must stay under sanitizer control.

## Important APIs/data structures
- `AddrHashMap<T, kSize>` is the main container template.
- `Bucket` contains a mutex, three inline `Cell`s, and an optional dynamically grown `AddBucket` overflow array.
- `Handle` is the scoped access object that acquires a bucket, exposes `operator->`/`operator*`, and optionally creates or removes an element.
- `ForEach` iterates through buckets while holding a lock that preserves table structure.

## Control flow
`Handle::acquire()` first attempts a lock-free lookup in inline cells, then a read-locked lookup in overflow cells, and finally a write-locked path for create/remove or conflict resolution. `Handle::release()` publishes a newly created entry with a release-store, clears removed entries, and compacts overflow storage when possible.

## Dependencies
It depends on sanitizer-common atomics, mutexes, base utilities, and the internal allocator for overflow bucket storage.

## Integration points
The map is a reusable runtime container, suitable for address-indexed metadata tables elsewhere in sanitizer runtimes. Because it uses `InternalAlloc`, it integrates cleanly with the allocator stack from the other files in this work item.

## Risks
The template requires `T` to be POD and does not enforce that at compile time. `ForEach` only stabilizes the container shape, not the stored value contents, so callers can still race on `T`. Overflow buckets are never freed once emptied, and the memory-ordering/retry logic is subtle enough that small changes can break correctness.

## Test/build signals
This is header-only template code. The comment block documents three supported usage modes, which effectively doubles as a test matrix: ordinary lookup/create, removal, and create-if-missing without guaranteed exclusive access.
