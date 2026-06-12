# Research: sources/llvm-project/libcxx/test/std/language.support/support.limits/support.limits.general/shared_mutex.version.compile.pass.cpp

## Purpose
This generated compile-pass test validates feature-test macros exposed by `<shared_mutex>`. It checks timed shared mutex support from C++14 and shared mutex support from C++17 onward.

## Important APIs and data structures
The macros under test are `__cpp_lib_shared_timed_mutex` with value `201402L` and `__cpp_lib_shared_mutex` with value `201505L`. They represent `std::shared_timed_mutex` and `std::shared_mutex` availability.

## Control flow
The file includes `<shared_mutex>` and `test_macros.h`, then branches by `TEST_STD_VER`. Pre-C++14 rejects both macros, C++14 requires only shared timed mutex, and C++17 and later require both macros with exact values.

## Dependencies
The source is marked `// UNSUPPORTED: no-threads`. It depends on `<shared_mutex>`, `test_macros.h`, generated support-limits metadata, and `_LIBCPP_VERSION` gates where libc++ status is relevant.

## Integration points
This test integrates shared mutex feature detection with libc++'s threading support and `<version>`. It also relates to the broader synchronization macro set checked by mutex, latch, semaphore, stop_token, and thread tests.

## Risks
The split between C++14 and C++17 support must remain precise. Defining `__cpp_lib_shared_mutex` in C++14 or exposing either macro in no-thread configurations would violate the tested contract.

## Test/build signals
Lit skips the file for `no-threads`; otherwise compile success confirms the expected macro presence and values for the active dialect.
