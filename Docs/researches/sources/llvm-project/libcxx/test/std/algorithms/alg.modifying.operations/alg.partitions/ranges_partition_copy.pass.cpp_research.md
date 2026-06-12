# Research: sources/llvm-project/libcxx/test/std/algorithms/alg.modifying.operations/alg.partitions/ranges_partition_copy.pass.cpp

## Purpose
C++20 ranges conformance test for `std::ranges::partition_copy`, covering iterator/sentinel and range overloads, result aliases, output iterator combinations, predicate/projection counting, and value stability in copied outputs.

## Important APIs/Data Structures
`std::ranges::partition_copy`, `std::ranges::partition_copy_result`, `std::ranges::in_out_out_result`, concept probes, `Uncopyable`, `counting_predicates.h`, `counting_projection.h`, output iterator wrappers, and `std::ranges::equal`.

## Control Flow
Constraint `static_assert`s verify invalid input, sentinel, output, and predicate cases are rejected. `test_one` builds expected true and false output arrays, calls both overload forms, checks exact result iterator positions, and validates output content. Additional sections exercise projections, uncopyable inputs copied through references, and counting utilities.

## Dependencies
Depends on ranges and concepts headers plus `almost_satisfies_types.h`, `counting_predicates.h`, `counting_projection.h`, and `test_iterators.h`. It is C++20-only.

## Integration Points
Provides ranges partition-copy coverage for libc++ algorithm result object conventions and iterator category support. It is the copy-producing peer of `ranges_partition.pass.cpp`.

## Risks
Regression risks include incorrect `in/out1/out2` result members, loss of relative order in either output, projection not being applied, excess predicate/projection calls, or accidentally requiring stronger iterator categories.

## Test/Build Signals
Compile-time concept and result-alias assertions catch signature issues. Runtime/constexpr assertions validate exact output arrays and iterator positions under the C++20 test gate.
