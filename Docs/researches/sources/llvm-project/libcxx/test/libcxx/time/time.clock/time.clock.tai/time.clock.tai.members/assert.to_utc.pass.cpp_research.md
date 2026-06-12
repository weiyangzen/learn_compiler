# Research: sources/llvm-project/libcxx/test/libcxx/time/time.clock/time.clock.tai/time.clock.tai.members/assert.to_utc.pass.cpp

## Purpose
Checks hardening assertions for `tai_clock::to_utc` when subtracting the TAI offset would underflow.

## Important APIs/Data Structures
`std::chrono::tai_clock::to_utc`, `tai_time`, `utc_time`, `tai_seconds`, duration aliases, and `TEST_LIBCPP_ASSERT_FAILURE`.

## Control Flow
The test calls safe minimum-plus-offset values and then one unit below for ns/us/ms/s. It also asserts that day/week/month/year inputs stay within representable bounds after conversion.

## Dependencies
Includes `<chrono>` and `check_assertion.h`. Lit requires C++20, unix headers, hardening, and available experimental tzdb support.

## Integration Points
Complements `tai_clock::from_utc` coverage and validates the inverse conversion's defensive arithmetic.

## Risks
The test is tied to libc++ hardening behavior and diagnostic wording, not only standard semantics.

## Test/Build Signals
Passing confirms underflow detection for fine-grained TAI inputs and valid handling for coarser durations.
