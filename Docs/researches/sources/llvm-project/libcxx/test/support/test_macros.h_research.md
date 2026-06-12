# Research: sources/llvm-project/libcxx/test/support/test_macros.h

## Purpose
Defines libc++ test-suite portability macros that normalize compiler, standard-version, feature, platform, diagnostic, constexpr, exception, allocation, Unicode, threading, filesystem, and ABI capability checks across many test configurations.

## Important APIs/Data Structures
TEST_STD_VER, TEST_HAS_FEATURE, TEST_HAS_BUILTIN, TEST_CONSTEXPR_* macros, ASSERT_NOEXCEPT, LIBCPP_ASSERT helpers, DoNotOptimize overloads, TEST_HAS_NO_* capability macros, diagnostic push/pop wrappers, and ABI/platform probes such as TEST_ABI_MICROSOFT.

## Control Flow
Preprocessor probes include <version> or <ciso646>, derive compiler and standard-version state, map language facilities to portable test macros, then expose assertion and workaround macros used by downstream tests. Runtime control flow is limited to DoNotOptimize and assertion wrappers.

## Dependencies
Depends on compiler predefined macros, libc++ configuration macros when _LIBCPP_VERSION is present, optional <features.h>, assert/stdlib for abort paths, and inline assembly or MSVC intrinsics for optimization barriers.

## Integration Points
This is a central support header included by most libc++ tests and many other support headers in this work item; changing it affects feature gating, lit expectation portability, and libc++-specific assertion behavior.

## Risks
High risk of broad test-suite churn from small macro changes, especially for C++03/frozen headers, sanitizers, Windows DLL allocation behavior, no-exceptions builds, and platform-specific attributes.

## Test/Build Signals
Build signal is compile-time inclusion under many language modes and platforms. Test failures generally appear as preprocessor gating mistakes, static_assert failures, or platform-specific compile errors rather than isolated unit failures.
