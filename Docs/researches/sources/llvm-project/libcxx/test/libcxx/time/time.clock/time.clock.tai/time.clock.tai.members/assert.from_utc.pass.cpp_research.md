# Research: sources/llvm-project/libcxx/test/libcxx/time/time.clock/time.clock.tai/time.clock.tai.members/assert.from_utc.pass.cpp

## Purpose
Checks hardening assertions for `tai_clock::from_utc` when UTC-to-TAI conversion would overflow.

## Important APIs/Data Structures
`std::chrono::tai_clock::from_utc`, `utc_time`, `tai_time`, duration aliases, and assertion testing helpers.

## Control Flow
Each fine-grained duration is tested at the maximum safe value and the first overflowing value after adding the TAI offset. Larger calendar durations are validated with static assertions and runtime calls.

## Dependencies
Includes `<chrono>` and `check_assertion.h`; requires C++20, tzdb-capable libc++, unix assertion support, and hardening mode.

## Integration Points
Protects chrono clock conversion arithmetic for TAI and mirrors GPS overflow coverage with a different offset.

## Risks
Relies on libc++'s exact assertion message and TAI offset constant. Platforms without verbose abort support are expected to fail in debug mode.

## Test/Build Signals
A passing run demonstrates safe boundary conversion and hard assertion on overflow in extensive/debug builds.
