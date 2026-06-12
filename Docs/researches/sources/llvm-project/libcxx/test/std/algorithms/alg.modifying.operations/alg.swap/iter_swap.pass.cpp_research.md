# Research: sources/llvm-project/libcxx/test/std/algorithms/alg.modifying.operations/alg.swap/iter_swap.pass.cpp

## Purpose
This conformance test verifies `std::iter_swap` swaps referenced values correctly across combinations of forward iterator wrappers and raw pointer-like iterators, with constexpr coverage where available.

## Important APIs/Data Structures
The key API is `std::iter_swap(a, b)`. `TestIterators` and nested `TestImpl` use `types::for_each` over `types::forward_iterator_list<int*>` to form the cartesian product of iterator types.

## Control Flow
For each iterator pair, the test initializes two integers, invokes `std::iter_swap`, and asserts that the values are exchanged. `test()` drives the iterator matrix and returns `true` for runtime and constexpr use.

## Dependencies
It includes `<algorithm>`, `<cassert>`, and libc++ helpers `test_macros.h`, `test_iterators.h`, and `type_algorithms.h`.

## Integration Points
The file integrates with libc++ generic iterator adapter tests, ensuring `iter_swap` dispatch works through wrapper reference types rather than only raw pointers.

## Risks
The scope is intentionally narrow: it checks value exchange only for `int` references and does not cover ADL customization, proxy references, or throwing swap behavior.

## Test/Build Signals
`main` always runs the runtime test. `static_assert(test())` is enabled for C++20 and later, matching the standard's constexpr status.
