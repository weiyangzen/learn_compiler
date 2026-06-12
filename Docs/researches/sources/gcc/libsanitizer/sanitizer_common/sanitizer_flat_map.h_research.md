# Research: sources/gcc/libsanitizer/sanitizer_common/sanitizer_flat_map.h

## Purpose
This header implements two simple integer-indexed map structures used by sanitizer internals: a fixed flat array and a sparse two-level map with on-demand secondary allocation.

## Important APIs/Data Structures
- `template <typename T, u64 kSize> class FlatMap`
- `template <typename T, u64 kSize1, u64 kSize2> class TwoLevelMap`
- `FlatByteMap` and `TwoLevelByteMap` aliases
- `TwoLevelMap` internals: `StaticSpinMutex mu_` and `atomic_uintptr_t map1_[kSize1]`

## Control Flow
- `FlatMap::Init` zeroes the entire backing array
- `TwoLevelMap::Init` zeros the first-level pointer table and initializes the mutex
- `operator[]` in `TwoLevelMap` calculates first- and second-level indices, lazily obtains a secondary block through `GetOrCreate`, and accesses it through the address-space view
- `Create` locks, rechecks, `MmapOrDie`s a secondary block, and publishes it with release semantics
- `MemoryUsage` and `TestOnlyUnmap` iterate the first-level table

## Dependencies
- `sanitizer_atomic.h` for atomic pointer publication
- `sanitizer_local_address_space_view.h` for abstracted loads/stores
- `sanitizer_mutex.h` and `sanitizer_common.h` for allocation/unmapping helpers

## Integration Points
The classes are generic storage primitives for runtime metadata, especially where zero-initialized sparse address maps are useful. The address-space-view template makes the same structure usable with alternate memory-access policies.

## Risks
- `TwoLevelMap` assumes each cell transitions from zero to a meaningful value once; semantics are not a general mutable map.
- The relaxed fast path intentionally leans on dependency ordering assumptions for performance, which is subtle on weakly ordered architectures.

## Test/Build Signals
- `static_assert(IsPowerOfTwo(kSize2))` enforces a layout invariant at compile time.
- The presence of `TestOnlyUnmap` is an explicit testability hook for cleanup in unit-style environments.
