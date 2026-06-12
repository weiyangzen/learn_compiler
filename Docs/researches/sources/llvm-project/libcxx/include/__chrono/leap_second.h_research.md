# Research: sources/llvm-project/libcxx/include/__chrono/leap_second.h

## Purpose

Defines experimental TZDB `chrono::leap_second` records and comparisons with system times.

## Important APIs and Data Structures

Provides class `leap_second` with private tagged constructor, `date()`, `value()`, equality and ordering with other leap seconds and `sys_time`, and `hash<chrono::leap_second>`.

## Control Flow

Comparisons against `sys_time` compare the leap second's date to the supplied time point after casting through compatible durations. Hashing combines the date and adjustment value.

## Dependencies

Depends on experimental TZDB gates, duration/system time, comparisons, hash, size_t, and config.

## Integration Points

Used by timezone database data structures and UTC/leap-second queries.

## Risks

Construction is intentionally private to trusted TZDB code. Comparison templates must handle arbitrary durations without losing ordering semantics around leap instants.

## Test/Build Signals

Tests should cover ordering with sys_time at different durations, equality, hash, private construction access through TZDB helpers, and feature-gated builds. These headers are gated heavily by `_LIBCPP_STD_VER`, localization, filesystem, and experimental TZDB macros, so build-matrix coverage matters.
