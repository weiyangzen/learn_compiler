# Research: sources/llvm-project/libcxx/test/std/time/time.zone/time.zone.exception/time.zone.exception.ambig/ctor.pass.cpp

## Purpose
Tests `std::chrono::ambiguous_local_time` construction and the exact `what()` message produced for ambiguous local times.

## Important APIs/Data Structures
Uses `local_time<Duration>`, `local_info`, `sys_info`, and `ambiguous_local_time`. The helper `test` constructs the exception and compares `exception.what()` to an expected multi-line string.

## Control Flow
`main` builds several ambiguous `local_info` scenarios with `PREV` and `NEXT` sys-info records. It covers nanoseconds before epoch, microseconds at epoch, milliseconds, very negative years, very positive years, and week-precision local time.

## Dependencies
Requires C++20 tzdb support with filesystem/localization. Includes `<chrono>`, `<string_view>`, and libc++ assertion/concat macros.

## Integration Points
Exercises chrono stream/format support used inside exception-message generation and validates inherited `runtime_error::what()` behavior.

## Risks
The test depends on exact libc++ message text, precision formatting, and negative/large year rendering. Months and years are intentionally not tested because they cannot be streamed.

## Test/Build Signals
Passing confirms constructor message generation handles ambiguous intervals, offsets, abbreviations, and duration precision.
