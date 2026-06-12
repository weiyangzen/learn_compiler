# Research: sources/gcc/libsanitizer/sanitizer_common/sanitizer_bitvector.h

## Purpose
Provides compact fixed-size bit vector primitives used by sanitizer analyses and graph algorithms. It includes both a single-word bit vector and a sparse-friendly two-level bit vector for larger fixed domains.

## Important APIs/Data Structures
- `BasicBitVector<basic_int_t>`: single-word fixed-size set with `kSize = sizeof(basic_int_t) * 8`.
- `TwoLevelBitVector<kLevel1Size, BV>`: hierarchical set with total size `BV::kSize * BV::kSize * kLevel1Size`.
- Shared operations:
  `clear`
  `setAll`
  `empty`
  `setBit`
  `clearBit`
  `getBit`
  `getAndClearFirstOne`
  `setUnion`
  `setIntersection`
  `setDifference`
  `copyFrom`
  `intersectsWith`
- Iterators for both bit-vector flavors that enumerate set-bit indexes without exposing internal storage.

## Control Flow
`BasicBitVector` is straightforward bit-twiddling on one integer word. `TwoLevelBitVector` keeps a level-1 summary vector indicating which level-2 blocks are non-empty. `setBit` lazily initializes a level-2 block summary bit, `clearBit` drops the summary bit when a block becomes empty, and set operations iterate only through active blocks when possible. `getAndClearFirstOne` and the iterator exploit the two-level structure to avoid scanning all possible bits in sparse cases.

## Dependencies
- Includes `sanitizer_common.h` for `uptr`, `CHECK`, and bit-index helpers such as `LeastSignificantSetBitIndex`.

## Integration Points
Used directly by higher-level graph structures such as `BVGraph`, and suitable for any sanitizer subsystem that needs fast set operations over a fixed, relatively small universe without heap allocation.

## Risks
- These types intentionally have no constructors in the sense that callers are expected to initialize them explicitly with `clear` or `setAll`; using uninitialized storage would be unsafe.
- `TwoLevelBitVector` trades memory for speed. Large template instantiations can become substantial static objects.
- `setIntersection` returns whether the state changed, not whether the result is non-empty; callers must not misread the boolean.

## Test/Build Signals
Relevant tests cover iteration order, union/intersection/difference behavior, clearing summary bits when child blocks empty out, and sparse-vs-dense cases. `BVGraph` integration tests also indirectly exercise this file heavily.
