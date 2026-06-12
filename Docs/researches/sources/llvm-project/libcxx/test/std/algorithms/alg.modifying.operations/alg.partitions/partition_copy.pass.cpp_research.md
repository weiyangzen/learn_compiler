# Research: sources/llvm-project/libcxx/test/std/algorithms/alg.modifying.operations/alg.partitions/partition_copy.pass.cpp

## Purpose
Conformance test for classic `std::partition_copy`, ensuring elements satisfying the predicate are copied to the first output and the remainder to the second output in input order.

## Important APIs/Data Structures
`std::partition_copy`, `std::pair<OutputIterator1, OutputIterator2>`, `cpp17_input_iterator`, `cpp17_output_iterator`, `is_odd`, `std::all_of`, and `std::none_of`. The outputs are zero-initialized arrays so unwritten tails can be checked in constexpr mode.

## Control Flow
The runtime test feeds an input range through input iterator wrappers, writes odds to `r1` and evens to `r2`, then verifies returned output positions and exact copied values. The constexpr helper performs the same partitioning and checks that only the expected prefixes are written.

## Dependencies
Uses `<algorithm>`, `<iterator>`, assertions, `test_macros.h`, and `test_iterators.h`. No project-wide dependencies are needed beyond libc++ test support headers.

## Integration Points
Covers the copying partition operation for classic algorithms and validates output iterator support through libc++'s iterator test wrappers.

## Risks
Potential failures include swapped true/false outputs, unstable copy order, incorrect returned iterators, or writing beyond the number of matching elements. The test does not stress overlapping outputs, which are outside the ordinary usage pattern here.

## Test/Build Signals
Runtime asserts validate exact output arrays. `static_assert(test_constexpr())` is enabled after C++17.
