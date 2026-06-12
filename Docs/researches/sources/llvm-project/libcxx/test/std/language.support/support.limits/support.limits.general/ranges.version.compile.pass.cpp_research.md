# Research: sources/llvm-project/libcxx/test/std/language.support/support.limits/support.limits.general/ranges.version.compile.pass.cpp

## Purpose
This generated support-limits test validates the feature-test macro surface of `<ranges>`. It covers the core ranges macro plus C++23 and C++26 range adaptor and algorithm additions.

## Important APIs and data structures
The tested macros include `__cpp_lib_ranges`, `__cpp_lib_ranges_zip`, `__cpp_lib_ranges_chunk`, `__cpp_lib_ranges_chunk_by`, `__cpp_lib_ranges_join_with`, `__cpp_lib_ranges_to_container`, `__cpp_lib_ranges_as_const`, `__cpp_lib_ranges_as_rvalue`, `__cpp_lib_ranges_repeat`, `__cpp_lib_ranges_stride`, `__cpp_lib_ranges_enumerate`, `__cpp_lib_ranges_concat`, `__cpp_lib_default_template_type_for_algorithm_values`, and `__cpp_lib_ranges_indices`. Values checked include `202110L`, `202202L`, `202207L`, `202302L`, `202403L`, `202406L`, and `202506L`.

## Control flow
The file includes `<ranges>` and `test_macros.h`, then branches through the generated `TEST_STD_VER` ladder. Pre-C++20 branches reject ranges macros. C++20 requires the baseline `__cpp_lib_ranges`. C++23 and later add adaptor macros, while C++26-or-later checks updated core ranges and newer adaptors with libc++ implementation gating where necessary.

## Dependencies
Dependencies are `<ranges>`, `test_macros.h`, generated support-limits metadata, and `_LIBCPP_VERSION` gates for unimplemented libc++ features.

## Integration points
This file is a central integration point for ranges conformance, because many other headers also expose `__cpp_lib_ranges` or ranges-related macros. It must align with `<version>`, iterator tests, numeric tests, tuple tests, and container range-construction tests.

## Risks
Ranges macros are highly granular and frequently updated. The largest risk is advertising a C++23/C++26 adaptor before the implementation is complete, or leaving `__cpp_lib_ranges` at an old value after implementing a standard revision.

## Test/build signals
Clean compilation indicates the `<ranges>` header exposes the expected macro set for the selected dialect and implementation status. Any mismatch is reported with a specific preprocessor `#error`.
