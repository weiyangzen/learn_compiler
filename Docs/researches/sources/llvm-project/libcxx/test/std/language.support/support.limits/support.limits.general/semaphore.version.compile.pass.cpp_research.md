# Research: sources/llvm-project/libcxx/test/std/language.support/support.limits/support.limits.general/semaphore.version.compile.pass.cpp

## Purpose
This generated support-limits test validates the feature-test macro exposed by `<semaphore>`. It ensures semaphore support is advertised only in C++20 and later thread-enabled configurations.

## Important APIs and data structures
The tested macro is `__cpp_lib_semaphore`, expected to be `201907L` in C++20 and later. It represents `std::counting_semaphore` and `std::binary_semaphore`.

## Control flow
The file includes `<semaphore>` and `test_macros.h`, then branches on `TEST_STD_VER`. Pre-C++20 modes reject the macro; C++20 and later require the macro and exact value, subject to libc++ implementation gating.

## Dependencies
The source is marked `// UNSUPPORTED: no-threads`. It depends on `<semaphore>`, `test_macros.h`, generated support-limits metadata, and `_LIBCPP_VERSION` conditionals.

## Integration points
This test integrates semaphore feature detection with libc++ threading support and `<version>`. It is part of the synchronization group alongside latch, mutex, shared_mutex, stop_token, and thread tests.

## Risks
No-thread configurations and implementation availability are the main risks. A macro definition without working semaphore support would mislead feature-detected code, while omission in C++20+ would hide standard functionality.

## Test/build signals
Lit skips this source for `no-threads`. In supported configurations, clean compilation confirms the macro is present only in the correct dialects and has value `201907L`.
