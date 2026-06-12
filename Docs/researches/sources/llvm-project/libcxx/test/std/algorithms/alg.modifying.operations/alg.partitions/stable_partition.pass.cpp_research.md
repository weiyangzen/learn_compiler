# Research: sources/llvm-project/libcxx/test/std/algorithms/alg.modifying.operations/alg.partitions/stable_partition.pass.cpp

## Purpose
Classic `std::stable_partition` conformance test covering stable ordering across many input shapes, iterator categories, allocation-sensitive behavior, and move-only pointer-like data.

## Important APIs/Data Structures
`std::stable_partition`, `std::is_partitioned`, predicates `is_odd`, `odd_first`, and `is_null`, `std::pair<int,int>` arrays, `std::unique_ptr`, `std::vector`, `count_new.h`, iterator wrappers, and `TEST_CONSTEXPR_CXX26`.

## Control Flow
The main templated test constructs arrays of pairs and runs stable partition over empty, one-element, mixed, all true, all false, and boundary-heavy cases. It verifies both returned iterator positions and the exact stable sequence. Later sections exercise vectors and allocation failure/limited allocation paths, then `test1` partitions unique pointers by nullness.

## Dependencies
Depends on `<algorithm>`, `<memory>`, `<vector>`, `count_new.h`, `test_iterators.h`, and `test_macros.h`. `count_new.h` is important for validating behavior under allocation constraints.

## Integration Points
This is the classic stable partition coverage for libc++ and anchors behavior that the ranges stable-partition test mirrors. It also interacts with allocator/new tracking infrastructure used across libc++ tests.

## Risks
Regressions could break stability, return an incorrect boundary, mishandle forward/bidirectional iterator strategies, leak/mis-handle allocations, or fail move-only values. Exact expected arrays make order regressions visible.

## Test/Build Signals
Runtime assertions cover layout and partitioning. The test is wrapped for constexpr availability through `TEST_CONSTEXPR_CXX26`, with `static_assert(test())` when the standard mode supports it.
