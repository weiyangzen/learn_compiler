# Research: sources/llvm-project/libcxx/test/std/language.support/support.limits/support.limits.general/scoped_allocator.version.compile.pass.cpp

## Purpose
This generated compile-pass test checks the feature-test macro exposed by `<scoped_allocator>`. It focuses on allocator traits' `is_always_equal` support.

## Important APIs and data structures
The only macro tested is `__cpp_lib_allocator_traits_is_always_equal`, expected to have value `201411L` in C++17 and later. The macro represents allocator traits support shared across allocator-aware library components.

## Control flow
The file includes `<scoped_allocator>` and `test_macros.h`, then branches by `TEST_STD_VER`. Pre-C++17 modes reject the macro. C++17, C++20, C++23, and C++26-or-later branches require the macro and compare it to `201411L`.

## Dependencies
Dependencies are `<scoped_allocator>`, `test_macros.h`, and the generated support-limits framework. The file has no unsupported annotations or implementation-specific gates.

## Integration points
This source participates in allocator feature-test macro consistency. The same macro is checked by container and memory headers, so `<scoped_allocator>` must match `<version>` and the allocator implementation.

## Risks
The risk is a header-local omission or stale value that makes allocator feature detection depend on include order. Premature exposure before C++17 would violate the dialect contract.

## Test/build signals
Compilation passing confirms `__cpp_lib_allocator_traits_is_always_equal` is absent before C++17 and present with `201411L` from C++17 onward.
