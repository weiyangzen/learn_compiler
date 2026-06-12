# Research: sources/llvm-project/libcxx/test/libcxx/algorithms/alg.modifying.operations/copy_move_nontrivial.pass.cpp

## Purpose
This C++20 libc++ test verifies that `std::copy`, `std::move`, their backward/count variants, and ranges equivalents do not use the raw `__builtin_memmove` path when that optimization would be observable or semantically invalid. It protects non-trivial assignment/construction, cross-type conversion, volatile, pointer-conversion, struct, union, and bool cases.

## Important APIs/Data Structures
The test overloads `__builtin_memmove` with a template that asserts false if selected. Fixture types include `S1`, `S2`, `U1`, `U2`, `NonTrivialMoveAssignment`, `NonTrivialMoveCtr`, `NonTrivialCopyAssignment`, and `NonTrivialCopyCtr`. Helper templates `make`, `make_internal_array`, `test_one`, `test_copy`, `test_move`, and type-specific wrappers drive algorithm instantiations over raw pointers and `contiguous_iterator`/`sized_sentinel`.

## Control Flow
`main` calls `test` at runtime and as a `static_assert`. `test` expands a matrix of copy and move scenarios. Each `test_one` prepares populated and empty inputs, runs a passed algorithm lambda, and checks that the destination contains element-wise assignment results without hitting the hijacked `memmove`.

## Dependencies
It includes `<algorithm>`, `<ranges>`, iterator/type traits headers, `test_iterators.h`, and `test_macros.h`. Lit disables pre-C++20, GCC, and modules because the test depends on a replacement builtin overload.

## Integration Points
The file exercises libc++ copy/move dispatch and iterator unwrapping logic, especially the boundary between optimized contiguous transfers and element-wise algorithms.

## Risks
False failures can occur if compiler builtin resolution changes. Missing a case risks silently re-enabling `memmove` for non-trivial or representation-changing assignments.

## Test/Build Signals
Successful runtime assertions and `static_assert(test())` show both runtime and constexpr paths preserve non-trivial semantics.
