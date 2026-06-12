# Research: sources/llvm-project/libcxx/test/std/language.support/support.limits/support.limits.general/list.version.compile.pass.cpp

## Purpose
This generated support-limits test validates the feature-test macros advertised by `<list>`. It covers allocator traits, incomplete element support, nonmember access, erase helpers, ranges construction, default algorithm value types, and constexpr list work.

## Important APIs and data structures
The macros under test are `__cpp_lib_allocator_traits_is_always_equal`, `__cpp_lib_incomplete_container_elements`, `__cpp_lib_nonmember_container_access`, `__cpp_lib_list_remove_return_type`, `__cpp_lib_erase_if`, `__cpp_lib_containers_ranges`, `__cpp_lib_default_template_type_for_algorithm_values`, and `__cpp_lib_constexpr_list`. Expected values include `201411L`, `201505L`, `201806L`, `202002L`, `202202L`, `202403L`, and `202502L`.

## Control flow
The file includes `<list>` and `test_macros.h`, then branches by `TEST_STD_VER` from pre-C++14 through C++26-or-later. Each branch enforces absence of future features and exact values for features active in that dialect. Late features may be conditioned on `_LIBCPP_VERSION` when libc++ has not implemented them.

## Dependencies
Dependencies are `<list>`, `test_macros.h`, generated support-limits metadata, and libc++ implementation availability gates.

## Integration points
The test integrates with container feature detection across sequence containers and with `<version>`. It is especially tied to list implementation milestones such as ranges constructors and constexpr container support.

## Risks
Container macro values are shared across several headers, so a mismatch can signal inconsistent generated metadata. C++26 `__cpp_lib_constexpr_list` is high risk because it should not be advertised before the full constexpr container implementation is ready.

## Test/build signals
A clean compile means `<list>` reports the correct macro set and values for the chosen standard mode. Any macro drift appears as a targeted compile-time failure.
