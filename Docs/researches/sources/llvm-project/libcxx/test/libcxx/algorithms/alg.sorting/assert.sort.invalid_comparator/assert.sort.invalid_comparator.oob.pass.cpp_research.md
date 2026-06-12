# Research: sources/llvm-project/libcxx/test/libcxx/algorithms/alg.sorting/assert.sort.invalid_comparator/assert.sort.invalid_comparator.oob.pass.cpp

## Purpose
This test verifies that, outside unchecked and debug comparator-validation modes, libc++ hardening catches out-of-bounds read risks caused by invalid comparators in `std::sort` and `std::nth_element` families.

## Important APIs/Data Structures
It uses `SortingFixture` and comparator data from `bad_comparator_values.h`/`invalid_comparator_utilities.h`. The fixture creates stable pointers and a checked predicate that asserts when the algorithm passes a pointer not in the known valid set. `TEST_LIBCPP_ASSERT_FAILURE` validates the hardening assertion.

## Control Flow
`main` calls `check_oob_sort_read` and `check_oob_nth_element_read`. Each function creates fresh element vectors, invokes classic and ranges algorithms with the invalid comparison matrix, and expects assertion failure before any unsafe memory read can proceed.

## Dependencies
The file includes algorithms, containers, memory, string, and the local invalid-comparator helper headers. Lit requires Unix headers, excludes pre-C++20, and excludes `none` and `debug` hardening modes.

## Integration Points
It targets sort/nth-element boundary checks and the assertion channel used by libc++ hardening builds.

## Risks
The test relies on carefully chosen comparator tables. Algorithm changes may need corresponding fixture updates if they stop reaching the same OOB-prone path.

## Test/Build Signals
Passing confirms the tested algorithms fail loudly for the crafted invalid comparator instead of reading outside the valid pointer set.
