# Research: sources/llvm-project/libcxx/test/libcxx/algorithms/pstl.iterator-requirements.verify.cpp

## Purpose
This verify test ensures libc++ PSTL algorithms emit compile-time diagnostics when passed iterators that do not meet required categories, especially when execution-policy overloads need forward or output iterators.

## Important APIs/Data Structures
The file defines `non_forward_iterator` as a `cpp17_input_iterator<int*>` and `non_output_iterator` derived from `forward_iterator<int*>` with output capability removed or impaired. Function `f` invokes many `<algorithm>` and `<numeric>` PSTL overloads using `std::execution::sequenced_policy`.

## Control Flow
There is no runtime flow. Compilation instantiates PSTL overloads with bad iterator categories and relies on expected diagnostics.

## Dependencies
It includes `<algorithm>`, `<execution>`, `<numeric>`, `<cstddef>`, and `test_iterators.h`. Lit requires `stdlib=libc++`, excludes incomplete PSTL-disabled builds and C++17, and uses `-verify-ignore-unexpected=error`.

## Integration Points
The file validates libc++ PSTL concept checks that protect policy-based algorithms from accepting iterators their backend cannot handle.

## Risks
Iterator requirement diagnostics are implementation-specific. Removing concept checks could lead to subtle backend bugs rather than clean compile failures.

## Test/Build Signals
Passing verify output means the tested PSTL algorithms reject insufficient iterator categories at compile time.
