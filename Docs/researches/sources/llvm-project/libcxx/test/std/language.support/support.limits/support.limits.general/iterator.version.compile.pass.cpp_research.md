# Research: sources/llvm-project/libcxx/test/std/language.support/support.limits/support.limits.general/iterator.version.compile.pass.cpp

## Purpose
This generated test validates feature-test macros supplied by `<iterator>`. It covers iterator utilities from C++14 through C++26 and checks both macro presence and exact revision values.

## Important APIs and data structures
The macro surface includes `__cpp_lib_null_iterators`, `__cpp_lib_make_reverse_iterator`, `__cpp_lib_nonmember_container_access`, `__cpp_lib_array_constexpr`, `__cpp_lib_constexpr_iterator`, `__cpp_lib_ssize`, `__cpp_lib_ranges`, and `__cpp_lib_move_iterator_concept`. Values checked include `201304L`, `201402L`, `201411L`, `201603L`, `201811L`, `201902L`, `202110L`, `202207L`, and the C++26 ranges update `202406L`.

## Control flow
The source includes `<iterator>` and `test_macros.h`, disables formatting, and then branches on `TEST_STD_VER` for pre-C++14, C++14, C++17, C++20, C++23, and C++26-or-later. Each branch rejects macros from future standards and requires the macros that should be visible in that dialect.

## Dependencies
Dependencies are `<iterator>`, `test_macros.h`, and the generated support-limits mechanism. No lit unsupported annotations are present, so the test is intended to compile in ordinary libc++ configurations.

## Integration points
This file is part of the feature-test macro conformance matrix for iterator and ranges support. It integrates with `<version>` consistency checks and with implementation work in iterator/ranges headers.

## Risks
Iterator support spans multiple library areas, so `__cpp_lib_ranges` and nonmember container access can drift from other headers. The C++26 value update for ranges is particularly sensitive because the macro may be present with a different value in older modes.

## Test/build signals
Successful compilation means `<iterator>` exposes the correct feature-test macro set for the selected `TEST_STD_VER`. Preprocessor failures identify the specific missing, extra, or incorrectly valued macro.
