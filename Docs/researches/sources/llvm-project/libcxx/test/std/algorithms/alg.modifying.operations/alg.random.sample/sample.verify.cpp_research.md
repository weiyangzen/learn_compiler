# Research: sources/llvm-project/libcxx/test/std/algorithms/alg.modifying.operations/alg.random.sample/sample.verify.cpp

## Purpose
Negative/verification test for `std::sample` argument constraints, primarily ensuring invalid iterator category combinations are rejected at compile time.

## Important APIs/Data Structures
`std::sample`, iterator wrappers, `std::minstd_rand`, and a templated `test<PopulationIterator, SampleIterator>` helper.

## Control Flow
The helper attempts to instantiate `std::sample` for a population iterator and sample iterator over fixed arrays. `main` selects the invalid combination intended for verify-mode compilation, so the test succeeds by producing the expected compile failure rather than runtime assertions.

## Dependencies
Uses `<algorithm>`, `<random>`, assertions, and `test_iterators.h`. It is disabled before C++17 via `UNSUPPORTED`.

## Integration Points
Provides compile-fail coverage for the classic sample algorithm, complementing the pass tests that exercise valid combinations.

## Risks
If constraints become too permissive, this verify test may compile when it should not. If diagnostics or requirements change, the test may need updated expected-error annotations in surrounding harness metadata.

## Test/Build Signals
The signal is compile-time verification, not runtime output. The file is gated away from pre-C++17 modes.
