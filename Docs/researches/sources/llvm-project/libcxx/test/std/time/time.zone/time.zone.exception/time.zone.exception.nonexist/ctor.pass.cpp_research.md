# Research: sources/llvm-project/libcxx/test/std/time/time.zone/time.zone.exception/time.zone.exception.nonexist/ctor.pass.cpp

## Purpose
Tests `std::chrono::nonexistent_local_time` construction and the exact `what()` text for local times that fall in a gap.

## Important APIs/Data Structures
Uses `local_time<Duration>`, `local_info` with `nonexistent`, `sys_info` for previous/next intervals, and `nonexistent_local_time`. The helper compares `what()` against expected multi-line output.

## Control Flow
`main` constructs gap scenarios for nanosecond, microsecond, millisecond, second, day, and week-like local times, including very negative and very positive years.

## Dependencies
Requires C++20 tzdb support with filesystem/localization. Includes chrono/string-view and libc++ diagnostic macros.

## Integration Points
Validates chrono exception message formatting across the same data structures returned by `time_zone::get_info(local_time)`.

## Risks
Exact message text, duration precision, and extreme year formatting are brittle by design. The file does not test month/year durations because they cannot be streamed.

## Test/Build Signals
Passing confirms nonexistent-time exceptions describe the gap endpoints and equivalent UTC instant correctly.
