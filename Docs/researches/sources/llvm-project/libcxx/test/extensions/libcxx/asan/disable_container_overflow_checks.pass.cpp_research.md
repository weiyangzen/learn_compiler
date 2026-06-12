# Research: sources/llvm-project/libcxx/test/extensions/libcxx/asan/disable_container_overflow_checks.pass.cpp

## Purpose
`disable_container_overflow_checks.pass.cpp` checks libc++ behavior when ASAN container-overflow checks are requested to be disabled.

## Important APIs/Data Structures
Important APIs/data structures are `std::vector`, `std::basic_string`, `std::deque`, `_LIBCPP_ENABLE_ASAN_CONTAINER_CHECKS`, and functions `vector`, `my_char_traits`, `string`, `deque`, `main`.

## Control Flow
The pass test writes into allocated-but-container-invalid storage to prove instrumentation is disabled; the verify test expects a compile-time diagnostic when disabling is impossible for an ASAN-instrumented libc++ build.

## Dependencies
Direct dependencies are `<deque>`, `<string>`, `<vector>`; lit annotations are `REQUIRES: asan`, `ADDITIONAL_COMPILE_FLAGS: -D__SANITIZER_DISABLE_CONTAINER_OVERFLOW__`, `XFAIL: libcpp-instrumented-with-asan`, `UNSUPPORTED: c++03, c++11, c++14`, `UNSUPPORTED: gcc`.

## Integration Points
It ties libc++ container annotations to Clang/compiler-rt ASAN behavior and the `__SANITIZER_DISABLE_CONTAINER_OVERFLOW__` compile-time macro.

## Risks
The checks are toolchain-specific; externally instantiated string members and ASAN-instrumented libc++ builds require special handling to avoid false positives.

## Test/Build Signals
Signals are the pass test running without ASAN container-overflow reports and the verify test emitting the expected diagnostic in instrumented builds.
