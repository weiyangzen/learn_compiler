# Research: sources/llvm-project/libcxx/test/std/utilities/function.objects/func.require/binary_function.pass.cpp

## Purpose
Tests the removed-in-C++17 legacy base class `std::binary_function` in the C++03 through C++14 modes where libc++ still provides it.

## Important APIs/Data Structures
The file instantiates `std::binary_function<int, short, bool>` and checks nested typedefs `first_argument_type`, `second_argument_type`, and `result_type` with `std::is_same`.

## Control Flow
`main` performs compile-time assertions only, then returns zero.

## Dependencies
Direct includes are `<functional>`, `<type_traits>`, `"test_macros.h"`, which keep the test focused on the named standard facility and the libc++ test support macros/helpers that appear in the source.

## Integration Points
This covers backwards compatibility for deprecated function-object adaptor support under the appropriate standard modes.

## Risks
Removing or changing these typedefs in supported legacy modes would break old code and older function-object adaptors.

## Test/Build Signals
Lit/build annotations: `REQUIRES: c++03 || c++11 || c++14`; `ADDITIONAL_COMPILE_FLAGS: -D_LIBCPP_DISABLE_DEPRECATION_WARNINGS`. Runtime `assert` checks and compile-time `static_assert`/`ASSERT_SAME_TYPE` checks are the primary pass signals.
