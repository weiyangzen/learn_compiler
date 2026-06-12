# Research: sources/llvm-project/libcxx/test/libcxx/algorithms/partial_sort_stability.pass.cpp

## Purpose
This test checks debug randomization of unspecified stability for `std::partial_sort` under `_LIBCPP_DEBUG_RANDOMIZE_UNSPECIFIED_STABILITY`.

## Important APIs/Data Structures
The test defines `MyType` with sortable keys and identity data, plus helpers `deterministic`, `test_randomization`, `test_same`, and `test_constexpr`. It uses arrays/vectors to compare element order before and after partial sorting.

## Control Flow
`main` executes runtime randomization checks and constexpr correctness checks. The algorithm is applied to deterministic input with equivalent keys; the test verifies sorted-part correctness while ensuring equivalent-element order is not accidentally stable in debug randomization mode.

## Dependencies
It includes `<algorithm>`, `<array>`, `<cassert>`, `<functional>`, `<iterator>`, `<vector>`, and `test_macros.h`. C++03 is unsupported and a debug-randomization macro is supplied by lit.

## Integration Points
The file covers libc++'s partial-sort implementation and debug randomization instrumentation for algorithms with unspecified stability.

## Risks
The test must separate legal instability from incorrect sorted output. A deterministic randomization seed change should not invalidate the intended property.

## Test/Build Signals
Passing means `partial_sort` remains correct and exposes unspecified stability under the debug randomization configuration.
