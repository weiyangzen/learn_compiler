# Research: sources/llvm-project/libcxx/test/std/language.support/support.limits/support.limits.general/set.version.compile.pass.cpp

## Purpose
This generated test validates the feature-test macros provided by `<set>`. It covers associative lookup, node extraction, nonmember access, erase helpers, heterogeneous erasure/insertion, and container ranges support.

## Important APIs and data structures
The macros checked are `__cpp_lib_allocator_traits_is_always_equal`, `__cpp_lib_generic_associative_lookup`, `__cpp_lib_node_extract`, `__cpp_lib_nonmember_container_access`, `__cpp_lib_erase_if`, `__cpp_lib_associative_heterogeneous_erasure`, `__cpp_lib_containers_ranges`, and `__cpp_lib_associative_heterogeneous_insertion`. Values include `201304L`, `201411L`, `201606L`, `202002L`, `202110L`, `202202L`, and `202306L`.

## Control flow
The file includes `<set>` and `test_macros.h`, then dispatches through `TEST_STD_VER` branches. Each branch rejects future macros and validates the exact values of macros that should be visible in that standard mode. Some C++26-facing paths are guarded by `_LIBCPP_VERSION`.

## Dependencies
Dependencies are `<set>`, `test_macros.h`, generated support-limits data, and libc++ implementation availability conditionals.

## Integration points
This file mirrors much of `<map>`'s associative-container feature surface and must stay synchronized with `<version>` and shared container implementation work.

## Risks
Associative feature macros can drift between `set` and `map`. Heterogeneous insertion is especially risky because the macro should be withheld until the complete set-family API is implemented.

## Test/build signals
Successful compilation means `<set>` reports the expected macro set and values for the active dialect. Any extra, missing, or stale macro causes a compile-time failure.
