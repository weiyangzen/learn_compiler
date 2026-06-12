# Research: sources/llvm-project/libcxx/test/libcxx/atomics/atomics.syn/wait.issue_85107.pass.cpp

## Purpose
Regression test for LLVM PR85107, where atomic wait could use a 32-bit native wait path for a 64-bit contention token and hang indefinitely.

## Important APIs/Data Structures
Uses `std::__cxx_contention_t`, `std::__cxx_atomic_contention_t`, `std::__atomic_wait_native`, `std::__libcpp_atomic_wait`, `std::atomic<bool>`, and `support::make_test_thread`.

## Control Flow
When contention tokens are 8 bytes and `long` is wider than 4 bytes, a timeout thread asserts the test has not hung. The main thread waits on a token whose high 32 bits differ, which would hang if the wrong wait primitive were used.

## Dependencies
Includes `<atomic>`, `<cassert>`, `<chrono>`, and `make_test_thread.h`. Requires C++20, threads, and a built library at least LLVM 19.

## Integration Points
Touches libc++ internal atomic wait dispatch and platform availability split between new sync APIs and fallback waiting.

## Risks
The test is conditional and may be a no-op on targets without the relevant type widths. It uses a long timeout to bound hangs rather than prove scheduling fairness.

## Test/Build Signals
Runtime pass; failure is either an assertion from the timeout thread or a hang caught by test infrastructure.
