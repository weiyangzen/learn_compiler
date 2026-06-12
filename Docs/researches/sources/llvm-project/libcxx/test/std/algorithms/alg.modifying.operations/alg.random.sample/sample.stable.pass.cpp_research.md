# Research: sources/llvm-project/libcxx/test/std/algorithms/alg.modifying.operations/alg.random.sample/sample.stable.pass.cpp

## Purpose
Focused stability check for `std::sample`, verifying when the algorithm should preserve population order in the output and when instability is permitted or expected based on iterator categories.

## Important APIs/Data Structures
`std::sample`, `std::mt19937`, `std::is_sorted`, iterator wrappers, and `test_stability<PopulationIterator, SampleIterator>`.

## Control Flow
`test_stability` repeatedly samples from a sorted population with a deterministic generator and records whether any sampled output prefix is not sorted. `main` invokes it with category combinations and an `expect_stable` flag to distinguish stable and unstable paths.

## Dependencies
Uses `<algorithm>`, `<random>`, assertions, `test_macros.h`, and `test_iterators.h`. It is C++17-only or later via the unsupported gate for older standards.

## Integration Points
Complements `sample.pass.cpp` by checking an observable order property rather than exact sampled values. It helps protect libc++'s sampling path selection.

## Risks
The instability check relies on deterministic PRNG behavior and enough repetitions to expose an unstable ordering. Algorithm changes may need updated expectations if the standard-permitted strategy changes while preserving requirements.

## Test/Build Signals
Runtime assertions compare observed instability with `expect_stable`. Pre-C++17 modes are unsupported.
