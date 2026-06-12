# Research: sources/llvm-project/libcxx/test/std/utilities/function.objects/comparisons/compare_three_way.pass.cpp

## Purpose
Tests `std::compare_three_way` in C++20, including SFINAE behavior, comparison category results, pointer comparison, and interaction with `three_way_comparable` requirements.

## Important APIs/Data Structures
Important entities include `test_sfinae`, `NotThreeWayComparable`, `WeaklyOrdered`, `std::compare_three_way`, `std::compare_three_way_result_t`, comparison category types, and `do_pointer_comparison_test` from `pointer_comparison_test_helper.h`.

## Control Flow
The test first statically probes callability and result types, then runs `test` to assert less/equal/greater outcomes for integers and custom weak ordering. It also checks pointer ordering coverage through the helper.

## Dependencies
Direct includes are `<compare>`, `<cassert>`, `<limits>`, `<type_traits>`, `"pointer_comparison_test_helper.h"`, which keep the test focused on the named standard facility and the libc++ test support macros/helpers that appear in the source.

## Integration Points
This integrates `<compare>` category machinery with the `<functional>` comparison object and libc++ pointer total-ordering support.

## Risks
Failure modes include unconstrained call operators accepting non-comparable types, wrong comparison category propagation, non-constexpr behavior, or broken pointer ordering semantics.

## Test/Build Signals
Lit/build annotations: `UNSUPPORTED: c++03, c++11, c++14, c++17`. Runtime `assert` checks and compile-time `static_assert`/`ASSERT_SAME_TYPE` checks are the primary pass signals.
