# Research: sources/llvm-project/libcxx/test/std/language.support/support.limits/support.limits.general/span.version.compile.pass.cpp

## Purpose
This generated compile-pass test validates feature-test macros exposed by `<span>`. It checks baseline C++20 span support and the later span bounds-checking feature macro.

## Important APIs and data structures
The macros under test are `__cpp_lib_span`, expected as `202002L` in C++20 and later, and `__cpp_lib_span_at`, expected as `202311L` in C++26-or-later. These correspond to `std::span` and the standard span `at` access update.

## Control flow
The file includes `<span>` and `test_macros.h`, then branches on `TEST_STD_VER`. Modes before C++20 reject both macros. C++20 and C++23 require `__cpp_lib_span` and reject `__cpp_lib_span_at`. C++26-or-later requires both macros with exact values.

## Dependencies
Dependencies are `<span>`, `test_macros.h`, and generated support-limits metadata. The source has no unsupported annotations or implementation-specific gates.

## Integration points
This file integrates span feature detection with `<version>` and with the ranges/view ecosystem that often consumes span-like types.

## Risks
The newer `__cpp_lib_span_at` macro must not be advertised in C++20 or C++23, even though baseline span is present. A wrong value for `__cpp_lib_span` would also break code that distinguishes early span drafts from the standardized feature.

## Test/build signals
Compile success means `<span>` exposes the correct macro set for the active dialect. Any extra, missing, or wrong-valued macro emits `#error`.
