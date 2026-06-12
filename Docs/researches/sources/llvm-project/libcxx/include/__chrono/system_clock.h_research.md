# Research: sources/llvm-project/libcxx/include/__chrono/system_clock.h

## Purpose

Declares libc++'s wall-clock `chrono::system_clock` and C++20 system-time aliases.

## Important APIs and Data Structures

Defines exported `system_clock` with `microseconds` duration, nested `rep`, `period`, `time_point`, `is_steady = false`, exported `now`, `to_time_t`, and `from_time_t`; C++20 aliases `sys_time`, `sys_seconds`, and `sys_days`.

## Control Flow

Clock operations are declared here and implemented out of line. Aliases bind system-clock time points to arbitrary durations.

## Dependencies

Depends on duration, time_point, config, `<ctime>`, and ABI annotations.

## Integration Points

Foundational for chrono wall time, calendar conversions, file clocks, timezone database types, formatting, and public `<chrono>`.

## Risks

Duration representation and `time_t` conversion semantics are ABI/user-visible. Precision loss in `to_time_t`/`from_time_t` must match standard and implementation policy.

## Test/Build Signals

Tests should cover `now` linkage, time_t round trips, alias availability, sys_days/sys_seconds conversions, C++20 gates, and ABI type expectations.
