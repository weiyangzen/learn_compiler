# Research: sources/llvm-project/libcxx/test/std/utilities/function.objects/comparisons/transparent.pass.cpp

## Purpose
Checks transparent marker exposure for C++14-and-later comparison function objects.

## Important APIs/Data Structures
The local `is_transparent` detector probes `T::is_transparent` on `std::less`, `std::less_equal`, `std::equal_to`, `std::not_equal_to`, `std::greater`, and `std::greater_equal` with concrete types, `void`, and default template arguments.

## Control Flow
`main` consists of static assertions that concrete typed comparators lack the marker while void/default specializations provide it.

## Dependencies
Direct includes are `<functional>`, `<string>`, `"test_macros.h"`, which keep the test focused on the named standard facility and the libc++ test support macros/helpers that appear in the source.

## Integration Points
The marker is consumed by heterogeneous lookup and generic comparator code, so this test covers public ABI/API shape rather than a specific runtime comparison.

## Risks
Incorrect marker placement can silently alter overload resolution and associative-container heterogeneous lookup behavior.

## Test/Build Signals
Lit/build annotations: `UNSUPPORTED: c++03, c++11`. Runtime `assert` checks and compile-time `static_assert`/`ASSERT_SAME_TYPE` checks are the primary pass signals.
