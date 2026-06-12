# Research: sources/llvm-project/compiler-rt/lib/sanitizer_common/tests/sanitizer_bitvector_test.cpp

## Purpose
`sanitizer_bitvector_test.cpp` stress-tests sanitizer bit-vector implementations against a reference `std::set` of enabled bits.

## Important APIs/Data Structures
It exercises `BasicBitVector` and `TwoLevelBitVector` through helpers `CheckBV()`, `Print()`, and `TestBitVector()`, with tests `SanitizerCommon.BasicBitVector` and `SanitizerCommon.TwoLevelBitVector`.

## Control Flow
The generic test randomly sets, clears, and queries bits, checks `empty()`, `set()`, `clear()`, `contains()`, and iteration behavior against the reference set, and repeats over expected sizes.

## Dependencies
It depends on `sanitizer_bitvector.h`, sanitizer test utilities, gtest, and C++ `algorithm`, `vector`, `random`, and `set`.

## Integration Points
Bit vectors are used by graph and allocator-related sanitizer data structures where compact membership tracking matters.

## Risks
Randomized tests can miss specific edge cases if the deterministic distribution changes. The reference set validates logical membership but not memory layout or performance characteristics.

## Test/Build Signals
Runtime signals are passing basic and two-level bit-vector tests, matching reference membership after many operations, and no iterator mismatches.
