# Research: sources/llvm-project/libcxx/test/std/language.support/support.limits/support.limits.general/typeinfo.version.compile.pass.cpp

## Purpose

This generated compile test verifies the feature-test macro exposure for `<typeinfo>`. Its sole feature target is `__cpp_lib_constexpr_typeinfo`, which should be absent before C++23 and present with the expected value once constexpr `type_info` support is available.

## Important APIs/Data Structures

The file has no runtime API definitions. The important public contract is `__cpp_lib_constexpr_typeinfo`, expected to have value `202106L` in C++23 and later. `TEST_STD_VER` drives which expectation is active.

## Control Flow

The preprocessor branches over `TEST_STD_VER < 14`, `== 14`, `== 17`, `== 20`, `== 23`, and `> 23`. All branches before C++23 reject a definition of `__cpp_lib_constexpr_typeinfo`; the C++23 and C++26 branches require the macro and compare it against `202106L`.

## Dependencies

The test includes `<typeinfo>` for the macro under test and `"test_macros.h"` for the standard-version abstraction. It relies on the libc++ test runner invoking the same source in the relevant language modes.

## Integration Points

This file is part of the support-limits feature-test macro suite and is generated from libc++ feature-test metadata. It validates that `<typeinfo>` and libc++ configuration headers publish the correct macro state without needing any `std::type_info` runtime usage.

## Risks

The test is small, so the main risk is metadata drift: if implementation or standard-version support changes without updating generated expectations, the compile test will fail. A premature macro definition in older modes would also incorrectly advertise API availability to user code.

## Test/Build Signals

The only success signal is compilation across the configured standard modes. Failures are direct `#error` diagnostics for either unexpected pre-C++23 macro exposure, missing C++23/C++26 exposure, or an incorrect value.
