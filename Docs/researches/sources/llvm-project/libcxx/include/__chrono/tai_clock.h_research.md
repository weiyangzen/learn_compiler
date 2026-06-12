# Research: sources/llvm-project/libcxx/include/__chrono/tai_clock.h

## Purpose

Defines C++20 experimental TZDB `chrono::tai_clock` and TAI time aliases.

## Important APIs and Data Structures

Provides `tai_time<_Duration>`, `tai_seconds`, and class `tai_clock` with UTC-based representation, `now`, `to_utc`, `from_utc`, and fixed `__offset{378691210}` seconds.

## Control Flow

`now()` converts current UTC time to TAI. `to_utc` subtracts the fixed offset after underflow checking, and `from_utc` adds it after overflow checking.

## Dependencies

Depends on experimental TZDB gates, assertions, duration, time_point, utc_clock, common_type, and config.

## Integration Points

Used by chrono clock conversion APIs, formatting, ostream support, and timezone-aware code when experimental TZDB support is fully enabled.

## Risks

TAI/UTC offset direction, boundary assertions, and feature gating are the main correctness risks. The comments note the standardized model does not perfectly model historical real-world TAI before UTC epoch details.

## Test/Build Signals

Tests should cover UTC/TAI round trips, offset examples, boundary overflow/underflow assertions, `now`, formatter/ostream integration, and enabled/disabled TZDB build matrices. These headers are gated heavily by `_LIBCPP_STD_VER`, localization, filesystem, and experimental TZDB macros, so build-matrix coverage matters.
