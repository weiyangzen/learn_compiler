# Research: sources/llvm-project/libcxx/test/std/algorithms/alg.modifying.operations/alg.replace/pstl.replace_copy.pass.cpp

## Purpose
PSTL execution-policy test for `std::replace_copy`, validating copy-out replacement behavior and returned output iterator under policy overloads.

## Important APIs/Data Structures
`std::replace_copy(policy, first, last, result, old, new)`, execution policies, iterator wrappers, `std::array`, `std::vector`, and type iteration helpers.

## Control Flow
The test functor invokes policy overloads on representative arrays including no matches, all matches, empty input, and normal mixed input. It checks that source data is preserved where intended, output arrays contain replacements, and returned positions are correct when observed.

## Dependencies
Uses `<algorithm>`, `<array>`, `<vector>`, assertions, `type_algorithms.h`, `test_execution_policies.h`, and `test_iterators.h`. Disabled for pre-C++17 and incomplete PSTL configurations.

## Integration Points
Validates libc++'s PSTL copy-producing replace overload and complements serial `replace_copy.pass.cpp` plus ranges replace-copy tests.

## Risks
Risks include writing into the wrong output position, mutating input unexpectedly, failing overlap-like cases covered in the file, or dispatching to non-policy overloads.

## Test/Build Signals
Runtime assertions across policies and iterator types; unsupported directives control build participation.
