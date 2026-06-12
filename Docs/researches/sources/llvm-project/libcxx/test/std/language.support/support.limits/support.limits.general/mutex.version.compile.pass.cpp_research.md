# Research: sources/llvm-project/libcxx/test/std/language.support/support.limits/support.limits.general/mutex.version.compile.pass.cpp

## Purpose
This generated test validates the feature-test macro supplied by `<mutex>`, specifically scoped lock support. It ensures threading builds advertise the C++17 synchronization feature only in the correct dialects.

## Important APIs and data structures
The macro under test is `__cpp_lib_scoped_lock`, with expected value `201703L` in C++17 and later. It corresponds to the availability of `std::scoped_lock`.

## Control flow
The file includes `<mutex>` and `test_macros.h`, then uses `TEST_STD_VER` branches. Modes before C++17 reject `__cpp_lib_scoped_lock`; C++17, C++20, C++23, and post-C++23 branches require it and validate `201703L`.

## Dependencies
The source depends on thread support and is marked `// UNSUPPORTED: no-threads`. It also depends on `<mutex>`, `test_macros.h`, and generated support-limits checks.

## Integration points
This file is part of libc++ synchronization feature-test coverage and must agree with `<version>` and the `<mutex>` implementation. It is related to other thread-gated support-limits tests such as latch, semaphore, shared_mutex, stop_token, and thread.

## Risks
The primary risk is advertising synchronization APIs in no-thread configurations or suppressing the macro in normal C++17+ builds. Either case breaks portable feature detection.

## Test/build signals
Lit skips the file when `no-threads` is active. In supported configurations, compilation passing confirms the macro presence and value.
