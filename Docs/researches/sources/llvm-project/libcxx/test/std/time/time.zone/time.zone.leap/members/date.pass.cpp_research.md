# Research: sources/llvm-project/libcxx/test/std/time/time.zone/time.zone.leap/members/date.pass.cpp

## Purpose
Tests `std::chrono::leap_second::date() const noexcept`.

## Important APIs/Data Structures
Uses synthetic leap seconds from `test_leap_second_create` and real entries from `get_tzdb().leap_seconds`. Checks return type `sys_seconds`.

## Control Flow
`test(leap_second, expected)` compares `date()` to the expected value and checks `noexcept`. `main` runs constexpr synthetic checks and a runtime real-tzdb check on the first leap second.

## Dependencies
Requires C++20 tzdb support with filesystem/localization. Includes chrono, concepts, cassert, `test_macros.h`, and `test_chrono_leap_second.h`.

## Integration Points
Validates accessor behavior for leap-second data loaded into the public tzdb.

## Risks
The real database must contain at least one leap second. Synthetic creation depends on libc++ test helper internals.

## Test/Build Signals
Passing confirms `date()` has the right type, value, constexpr behavior, and no-throw guarantee.
