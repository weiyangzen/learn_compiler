# Research: sources/llvm-project/libcxx/include/__chrono/gps_clock.h

## Purpose

Defines C++20 experimental TZDB `chrono::gps_clock` and GPS time aliases.

## Important APIs and Data Structures

Provides `gps_time<_Duration>`, `gps_seconds`, and class `gps_clock` with UTC-based representation, `now`, `to_utc`, `from_utc`, and fixed `__offset{315964809}` seconds.

## Control Flow

`now()` converts `utc_clock::now()` to GPS. `to_utc` and `from_utc` add or subtract the fixed offset after checking for underflow or overflow.

## Dependencies

Depends on experimental TZDB gates, assertions, duration, time_point, utc_clock, common_type, and config.

## Integration Points

Used by chrono timezone/clock conversions, formatting, and ostream support when experimental TZDB, filesystem, localization, and timezone database support are enabled.

## Risks

The offset direction and overflow assertions are the key correctness points. Availability depends on several macros, so accidental exposure in unsupported builds is a risk.

## Test/Build Signals

Tests should cover UTC/GPS round trips, boundary assertions, `now`, alias types, formatter/ostream integration, and feature-gated builds. These headers are gated heavily by `_LIBCPP_STD_VER`, localization, filesystem, and experimental TZDB macros, so build-matrix coverage matters.
