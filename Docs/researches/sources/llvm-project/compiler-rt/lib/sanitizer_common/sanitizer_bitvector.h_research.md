# Research: sources/llvm-project/compiler-rt/lib/sanitizer_common/sanitizer_bitvector.h

## Purpose

This header implements fixed-size bit vectors for sanitizer runtime algorithms. It provides a single-word `BasicBitVector` and a sparse-friendly `TwoLevelBitVector` for larger fixed domains.

## Important APIs/Data Structures

`BasicBitVector<basic_int_t>` stores bits in one integer and exposes `clear`, `setAll`, `empty`, `setBit`, `clearBit`, `getBit`, `getAndClearFirstOne`, set union/intersection/difference, `copyFrom`, `intersectsWith`, and an iterator over set bits. `TwoLevelBitVector<kLevel1Size, BV>` stores first-level summary vectors and second-level vectors, exposing analogous operations and an iterator.

## Control Flow

Single-word operations manipulate bit masks directly. Two-level operations decompose an index into `(i0, i1, i2)`, use `l1_` to indicate which second-level vectors contain set bits, and lazily clear second-level vectors when first activated. Iteration and `getAndClearFirstOne` walk only populated summaries, which improves sparse performance.

## Dependencies

It includes `sanitizer_common.h` for integer types, checks, and bit-index helpers such as `LeastSignificantSetBitIndex`.

## Integration Points

Bit vectors are used by sanitizer algorithms that need compact fixed-domain sets, including graph utilities in `sanitizer_bvgraph.h`. The implementation avoids heap allocation and standard library dependencies.

## Risks

Objects have no constructor, so callers must explicitly call `clear` or initialize storage before use. Bounds are enforced with checks, but unchecked release misuse can corrupt state. Two-level `setAll` can be expensive for large `kLevel1Size`; sparse operations are the expected common case.

## Test/Build Signals

Useful signals are unit tests for bit set/clear/query operations, iterator correctness, set algebra operations, sparse and full-vector cases, and debug builds that exercise index bounds checks.
