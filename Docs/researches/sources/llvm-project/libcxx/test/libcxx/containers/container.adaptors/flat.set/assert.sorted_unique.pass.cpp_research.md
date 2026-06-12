# Research: sources/llvm-project/libcxx/test/libcxx/containers/container.adaptors/flat.set/assert.sorted_unique.pass.cpp

## Purpose
Exercises libc++ hardening/debug assertions for invalid flat set operations and checks the expected assertion messages.

## Important APIs/Data Structures
Includes: `flat_set`, `functional`, `initializer_list`, `memory`, `utility`, `vector`, `check_assertion.h`. Primary API/member references: `insert`, `at`, `begin`, `end`, `replace`, `key`. Local functions: `main`.

## Control Flow
The `main` function constructs small containers, performs one invalid operation at a time, and wraps each in `TEST_LIBCPP_ASSERT_FAILURE` when an assertion is expected. Some tests also perform valid operations first to establish baseline behavior.

## Dependencies
Depends on libc++ lit infrastructure and the headers named in the source file. Assertion checks depend on libc++ test support (`check_assertion.h`/assert macros) and usually Unix-style abort interception. Lit constraints/directives: `REQUIRES: has-unix-headers`, `UNSUPPORTED: c++03, c++11, c++14, c++17, c++20`, `UNSUPPORTED: libcpp-hardening-mode=none`, `REQUIRES: libcpp-hardening-mode=debug`, `XFAIL: libcpp-hardening-mode=debug && availability-verbose_abort-missing`.

## Integration Points
This report maps to a libc++ test-suite entry for `std::flat_set`. It integrates with upstream lit feature selection through file comments, with compile/verify/pass naming conventions, and with shared libc++ test headers when present. Failures point at either public container API conformance or libc++-specific debug, ABI, sanitizer, or diagnostic behavior.

## Risks
Assertion text and hardening mode requirements are brittle across libc++ debug-mode changes. Flat-container tests target C++23-and-later APIs and libc++ extensions, so standard-version guards matter.

## Test/Build Signals
Test mode: runtime pass. Expected signals include `TEST_LIBCPP_ASSERT_FAILURE`. Lit directives present: `REQUIRES: has-unix-headers`, `UNSUPPORTED: c++03, c++11, c++14, c++17, c++20`, `UNSUPPORTED: libcpp-hardening-mode=none`, `REQUIRES: libcpp-hardening-mode=debug`, `XFAIL: libcpp-hardening-mode=debug && availability-verbose_abort-missing`. A successful signal is clean compilation for compile tests, matching diagnostics for verify tests, or zero process exit after assertions for pass tests.
