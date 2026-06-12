# Research: sources/llvm-project/libcxx/test/std/algorithms/alg.sorting/alg.three.way/lexicographical_compare_three_way_comp.verify.cpp

## Purpose
This negative compile test verifies diagnostics for invalid `std::lexicographical_compare_three_way` comparator usage and invalid random-access iterator difference types. It is intended to fail compilation in specific, expected ways.

## Important APIs/data structures
Important APIs are the comparator overload of `std::lexicographical_compare_three_way`, `std::compare_three_way`, and libc++ `RandomAccessIteratorBadDifferenceType`. The helper `incorrect_comparator` returns `bool`, which is not a comparison category.

## Control flow
`test_incorrect_comparator` invokes the algorithm with a bool-returning comparator and annotates expected static-assert and conversion errors. The remaining two functions invoke the algorithm with a bad random-access iterator as the first or second range and expect a static assertion about non-integral `difference_type`.

## Dependencies
Depends on `<array>`, `<algorithm>`, `<cassert>`, `<compare>`, `test_macros.h`, and `almost_satisfies_types.h`. It is disabled before C++20.

## Integration points
This verify test integrates with libc++'s lit diagnostic checking and complements the positive comparator test by ensuring invalid forms produce the intended user-facing failures.

## Risks
The expected-error text is tightly coupled to libc++ diagnostics; wording or assertion-location changes can require test updates even when behavior remains correct. It also intentionally does not run at runtime.

## Test/build signals
Pass signal is lit seeing the annotated `expected-error` diagnostics. A clean compile would be a failure for this file.
