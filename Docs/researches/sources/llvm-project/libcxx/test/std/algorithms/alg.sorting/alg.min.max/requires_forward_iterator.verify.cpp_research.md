# Research: sources/llvm-project/libcxx/test/std/algorithms/alg.sorting/alg.min.max/requires_forward_iterator.verify.cpp

## Purpose
This negative compile test verifies that legacy `std::min_element`, `std::max_element`, and `std::minmax_element` reject input iterators and require forward iterators.

## Important APIs/Data Structures
- `std::min_element`, `std::max_element`, and `std::minmax_element`.
- `cpp17_input_iterator<const int*>` from libc++ `test_iterators.h`.
- Lit `expected-error` annotations matching libc++ diagnostic text.

## Control Flow
`main` creates a small array, wraps its begin/end pointers in a C++17 input iterator type, and calls each algorithm in a block annotated with the expected compile error. A successful test is a failed compilation with the expected diagnostics.

## Dependencies
Uses `<algorithm>`, `<iterator>`, and libc++ test iterators. This is a `.verify.cpp` test rather than a normal passing executable.

## Integration Points
The file integrates with Clang/libc++ lit verify mode to enforce diagnostic coverage for algorithm iterator category requirements.

## Risks
The expected diagnostic strings are libc++ implementation-specific. Changing assertion wording in the library can break this test even if the semantic constraint remains correct.

## Test/Build Signals
The test passes only when compilation emits all three expected errors: min, max, and minmax element each require a ForwardIterator.
