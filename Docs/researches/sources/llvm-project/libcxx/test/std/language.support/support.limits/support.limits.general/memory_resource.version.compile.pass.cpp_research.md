# Research: sources/llvm-project/libcxx/test/std/language.support/support.limits/support.limits.general/memory_resource.version.compile.pass.cpp

## Purpose
This generated compile-pass test verifies feature-test macros for `<memory_resource>`. It checks polymorphic allocator and memory resource macro availability and values across dialect modes.

## Important APIs and data structures
The tested macros are `__cpp_lib_memory_resource`, expected as `201603L` starting in C++17, and `__cpp_lib_polymorphic_allocator`, expected as `201902L` starting in C++20. These macros represent standard PMR facilities and the later polymorphic allocator improvements.

## Control flow
After including `<memory_resource>` and `test_macros.h`, the test branches by `TEST_STD_VER`. Pre-C++17 branches reject both macros. C++17 requires memory resource support but rejects polymorphic allocator updates. C++20 and later require both macros with exact values.

## Dependencies
Dependencies are `<memory_resource>`, `test_macros.h`, generated support-limits metadata, and `_LIBCPP_VERSION` conditionals for libc++ implementation-specific handling.

## Integration points
The file integrates PMR feature detection with libc++'s support-limits suite and `<version>`. It also connects to allocator-related feature-test macros checked in container and memory headers.

## Risks
PMR feature availability can vary by implementation maturity. Advertising `__cpp_lib_polymorphic_allocator` too early would imply C++20-level PMR behavior that may not be implemented.

## Test/build signals
Compilation succeeds only when `<memory_resource>` exports exactly the expected feature macros for the selected standard version. Preprocessor failures identify the affected macro.
