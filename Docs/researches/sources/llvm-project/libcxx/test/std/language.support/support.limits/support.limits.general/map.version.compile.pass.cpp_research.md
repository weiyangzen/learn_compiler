# Research: sources/llvm-project/libcxx/test/std/language.support/support.limits/support.limits.general/map.version.compile.pass.cpp

## Purpose
This generated test verifies the feature-test macros provided by `<map>`. It covers associative-container functionality from C++14 through C++26, including lookup, node extraction, erase helpers, ranges construction, tuple-like support, and heterogeneous operations.

## Important APIs and data structures
The checked macros are `__cpp_lib_allocator_traits_is_always_equal`, `__cpp_lib_generic_associative_lookup`, `__cpp_lib_map_try_emplace`, `__cpp_lib_node_extract`, `__cpp_lib_nonmember_container_access`, `__cpp_lib_erase_if`, `__cpp_lib_associative_heterogeneous_erasure`, `__cpp_lib_containers_ranges`, `__cpp_lib_tuple_like`, and `__cpp_lib_associative_heterogeneous_insertion`. Expected values include `201304L`, `201411L`, `201606L`, `202002L`, `202110L`, `202202L`, `202207L`, `202306L`, and the C++26 tuple-like update `202311L`.

## Control flow
The file includes `<map>` and `test_macros.h`, then uses the standard support-limits `TEST_STD_VER` ladder. Each branch rejects macros not yet standardized and checks exact values for macros that should be available. Some newer paths are guarded by `_LIBCPP_VERSION` for unimplemented libc++ features.

## Dependencies
Dependencies are `<map>`, `test_macros.h`, generated support-limits metadata, and libc++ implementation availability conditionals.

## Integration points
This test connects the map implementation with shared associative-container macro policy and `<version>`. It should evolve in step with `<set>` for common associative features and with tuple-like changes shared by pair/tuple-related headers.

## Risks
Associative macro definitions are easy to make inconsistent across `map` and `set`. Heterogeneous insertion and C++26 tuple-like values are especially sensitive because advertising them before complete implementation would mislead generic code.

## Test/build signals
Successful compilation means `<map>` emits the correct feature-test macro set and values for the current dialect. Any discrepancy fails as a compile-time `#error`.
