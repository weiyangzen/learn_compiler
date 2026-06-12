# Research: sources/llvm-project/libcxx/test/std/language.support/support.limits/support.limits.general/new.version.compile.pass.cpp

## Purpose
This generated support-limits test validates feature-test macros provided by `<new>`. It covers low-level allocation and object lifetime features from C++17 through C++26.

## Important APIs and data structures
The macros tested are `__cpp_lib_launder` with value `201606L`, `__cpp_lib_hardware_interference_size` with value `201703L`, `__cpp_lib_destroying_delete` with value `201806L`, and `__cpp_lib_constexpr_new` with value `202406L`. These map to `std::launder`, cache-line interference size constants, destroying delete, and constexpr allocation support.

## Control flow
The file includes `<new>` and `test_macros.h`, then follows the `TEST_STD_VER` branches. C++14 and earlier reject all macros. C++17 requires `launder` and hardware interference support. C++20 and C++23 add destroying delete. C++26-or-later also requires `__cpp_lib_constexpr_new`.

## Dependencies
Dependencies are `<new>`, `test_macros.h`, and the generated support-limits framework. There are no unsupported lit annotations or libc++-specific implementation guards in this file.

## Integration points
The test integrates low-level language-library feature detection with `<version>` and with compiler/library support for allocation and object lifetime facilities.

## Risks
Some macros depend on compiler capabilities as well as library declarations. Advertising `__cpp_lib_constexpr_new` before full constexpr allocation support would give a false signal to generic code.

## Test/build signals
Successful compilation confirms that `<new>` reports the expected macro set for the active standard dialect. Incorrect macro state or values produce compile-time `#error` failures.
