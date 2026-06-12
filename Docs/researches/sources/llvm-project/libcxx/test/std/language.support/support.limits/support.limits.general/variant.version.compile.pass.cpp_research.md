# Research: sources/llvm-project/libcxx/test/std/language.support/support.limits/support.limits.general/variant.version.compile.pass.cpp

## Purpose

This generated compile test verifies feature-test macros exposed by `<variant>`. It checks the main variant macro across C++17 and later, plus C++26 feature signals for constrained equality and freestanding variant support.

## Important APIs/Data Structures

The file does not instantiate `std::variant`; it checks macro contracts. The important macros are `__cpp_lib_variant`, `__cpp_lib_constrained_equality`, and `__cpp_lib_freestanding_variant`. `__cpp_lib_variant` is expected as `202102L` in C++17, `202106L` in C++20 and C++23, and `202306L` in C++26.

## Control Flow

Branches are selected with `TEST_STD_VER`. C++14 and earlier require all three macros to be absent. C++17 requires only `__cpp_lib_variant` with the C++17 expected value. C++20 and C++23 require the updated variant macro value while still rejecting constrained equality and freestanding variant. The C++26 branch requires constrained equality, conditionally checks freestanding variant for non-libc++ implementations, and requires the newer `__cpp_lib_variant` value.

## Dependencies

The test includes `<variant>` and `"test_macros.h"`. It uses `_LIBCPP_VERSION` to reject `__cpp_lib_freestanding_variant` when compiling libc++, because generated metadata records that feature as unimplemented there.

## Integration Points

This file validates the `<variant>` header's feature-test macro behavior in the support-limits suite. It is coupled to libc++'s generated feature-test macro metadata and to implementation status for freestanding support.

## Risks

The main risk is value drift as variant-related papers are implemented. The C++26 branch is especially sensitive because it combines a new `__cpp_lib_variant` value, constrained equality, and a libc++-specific freestanding guard. Updating the source by hand would conflict with the generated-file workflow.

## Test/Build Signals

Success is a clean compile under all selected standard modes. Failures are compile-time `#error` messages for missing macros, premature definitions, unimplemented libc++ definitions, or wrong macro values.
