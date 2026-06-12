# Research: sources/llvm-project/libcxx/test/std/language.support/support.limits/support.limits.general/vector.version.compile.pass.cpp

## Purpose

This generated compile test verifies feature-test macros exposed by `<vector>`. It tracks container-wide and vector-specific feature availability from C++17 through C++26, including allocator traits, incomplete element support, nonmember access, constexpr vector, erase helpers, ranges-aware containers, and a C++26 algorithm-value feature.

## Important APIs/Data Structures

The file does not construct `std::vector`; its API surface is the feature macro list. Important macros are `__cpp_lib_allocator_traits_is_always_equal`, `__cpp_lib_incomplete_container_elements`, `__cpp_lib_nonmember_container_access`, `__cpp_lib_constexpr_vector`, `__cpp_lib_erase_if`, `__cpp_lib_containers_ranges`, and `__cpp_lib_default_template_type_for_algorithm_values`.

## Control Flow

The preprocessor branches on `TEST_STD_VER`. Pre-C++17 modes reject all listed macros. C++17 requires allocator always-equal, incomplete container elements, and nonmember container access. C++20 adds constexpr vector and `erase_if`. C++23 adds containers-ranges. C++26 retains those expectations and conditionally checks `__cpp_lib_default_template_type_for_algorithm_values`: non-libc++ implementations should expose it with `202403L`, while libc++ rejects it as unimplemented.

## Dependencies

The file includes `<vector>` and `"test_macros.h"`. It relies on `_LIBCPP_VERSION` to model the current libc++ implementation gap for the C++26 default-template-type feature and on the test harness to build the file under multiple language standards.

## Integration Points

This support-limits test validates the public macro contract of `<vector>` and shared container support code. It is generated from libc++ feature-test metadata, so it should be updated through the generator inputs when feature status or macro values change.

## Risks

Shared container macros can be affected by changes outside `<vector>`, so accidental transitive macro definitions may break older standard branches. The C++26 default-template-type check is a known drift point: when libc++ implements the feature, the `_LIBCPP_VERSION` branch and generator metadata must change together.

## Test/Build Signals

A clean compile confirms that `<vector>` exposes the expected feature-test macros and exact values for the active standard mode. Any mismatch stops compilation with a `#error` naming the macro and the violated expectation.
