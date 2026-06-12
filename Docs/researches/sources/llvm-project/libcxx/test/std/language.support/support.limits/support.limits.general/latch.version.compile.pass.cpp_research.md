# Research: sources/llvm-project/libcxx/test/std/language.support/support.limits/support.limits.general/latch.version.compile.pass.cpp

## Purpose
This generated compile-pass test verifies the `<latch>` feature-test macro contract. It ensures latch support is advertised only in C++20 and later thread-enabled configurations.

## Important APIs and data structures
The tested macro is `__cpp_lib_latch`, with expected value `201907L` starting in C++20. The macro represents availability of `std::latch` in the standard library.

## Control flow
The file includes `<latch>` and `test_macros.h`, then uses `TEST_STD_VER` branches. Before C++20, `__cpp_lib_latch` must be absent. In C++20, C++23, and later, the macro is required unless a libc++ implementation gate indicates the feature is not available.

## Dependencies
The source depends on thread support and is marked `// UNSUPPORTED: no-threads`. It also depends on `_LIBCPP_VERSION` conditionals in the generated checks, `<latch>`, and `test_macros.h`.

## Integration points
This test integrates with libc++ threading support, the support-limits generator, and `<version>` feature-test macro reporting. It validates the header-level signal that user code uses before including or using `std::latch`.

## Risks
Threading configuration is the key risk. Advertising `__cpp_lib_latch` in a no-thread build or before the implementation is enabled would create a false-positive feature signal. Omitting it in C++20+ would hide supported synchronization APIs.

## Test/build signals
Lit skips the test for `no-threads`; otherwise compilation without `#error` confirms the macro state and value for the active standard mode.
