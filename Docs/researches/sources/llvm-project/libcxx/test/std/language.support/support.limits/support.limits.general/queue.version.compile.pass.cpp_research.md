# Research: sources/llvm-project/libcxx/test/std/language.support/support.limits/support.limits.general/queue.version.compile.pass.cpp

## Purpose
This generated support-limits test verifies feature-test macros exposed by `<queue>`. It covers C++23 container adaptor construction/ranges support and C++26 constexpr queue support.

## Important APIs and data structures
The checked macros are `__cpp_lib_adaptor_iterator_pair_constructor` with value `202106L`, `__cpp_lib_containers_ranges` with value `202202L`, and `__cpp_lib_constexpr_queue` with value `202502L`. These map to queue/priority_queue adaptor construction improvements, range-aware containers, and constexpr adaptor support.

## Control flow
The source includes `<queue>` and `test_macros.h`, then branches on `TEST_STD_VER`. Modes before C++23 reject the adaptor/ranges macros. C++23 requires the two C++23 macros and rejects constexpr queue. C++26-or-later also requires `__cpp_lib_constexpr_queue`.

## Dependencies
Dependencies are `<queue>`, `test_macros.h`, and generated support-limits metadata. There are no lit unsupported annotations or implementation-specific guards in this file.

## Integration points
This file integrates container adaptor macro reporting with the broader container/ranges support-limits tests and `<version>`. It is closely related to the `<stack>` test for shared adaptor features.

## Risks
Adaptor features are shared across headers, so inconsistencies between `<queue>` and `<stack>` are a risk. Advertising constexpr queue before the adaptor implementation is constexpr-ready would produce false feature detection.

## Test/build signals
Compilation passing means `<queue>` reports exactly the expected adaptor/ranges/constexpr macros for the active standard mode. Failures are preprocessor `#error` diagnostics.
