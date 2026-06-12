# Research: sources/llvm-project/libcxx/test/libcxx/containers/sequences/vector/debug.iterator.subtract.pass.cpp

## Purpose
Checks legacy libc++ debug-mode iterator/container ownership validation for a vector operation.

## Important APIs/Data Structures
Includes: `vector`, `check_assertion.h`, `min_allocator.h`. Primary API/member references: `at`, `begin`. Local functions: `main`.

## Control Flow
The `main` function constructs small containers, performs one invalid operation at a time, and wraps each in `TEST_LIBCPP_ASSERT_FAILURE` when an assertion is expected. Some tests also perform valid operations first to establish baseline behavior.

## Dependencies
Depends on libc++ lit infrastructure and the headers named in the source file. Assertion checks depend on libc++ test support (`check_assertion.h`/assert macros) and usually Unix-style abort interception. Allocator-sensitive paths use libc++ test allocators to exercise custom pointer and allocation layouts. Lit constraints/directives: `REQUIRES: has-unix-headers`, `UNSUPPORTED: !libcpp-has-legacy-debug-mode, c++03`.

## Integration Points
This report maps to a libc++ test-suite entry for `std::vector`. It integrates with upstream lit feature selection through file comments, with compile/verify/pass naming conventions, and with shared libc++ test headers when present. Failures point at either public container API conformance or libc++-specific debug, ABI, sanitizer, or diagnostic behavior.

## Risks
Assertion text and hardening mode requirements are brittle across libc++ debug-mode changes.

## Test/Build Signals
Test mode: runtime pass. Expected signals include `TEST_LIBCPP_ASSERT_FAILURE`. Lit directives present: `REQUIRES: has-unix-headers`, `UNSUPPORTED: !libcpp-has-legacy-debug-mode, c++03`. A successful signal is clean compilation for compile tests, matching diagnostics for verify tests, or zero process exit after assertions for pass tests.
