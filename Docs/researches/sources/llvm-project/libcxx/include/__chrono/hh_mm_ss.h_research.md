# Research: sources/llvm-project/libcxx/include/__chrono/hh_mm_ss.h

## Purpose

Implements C++20 `chrono::hh_mm_ss`, a decomposition of a duration into sign, hours, minutes, seconds, and subseconds.

## Important APIs and Data Structures

Defines class template `hh_mm_ss<_Duration>`, `fractional_width`, `precision`, accessors, `to_duration`, conversion to precision, CTAD support, and helpers `is_am`, `is_pm`, `make12`, and `make24`.

## Control Flow

Construction records whether the input duration is negative, takes the absolute value, then duration-casts successive remainders to hours, minutes, seconds, and fractional precision. `to_duration` recombines the pieces and reapplies the sign.

## Dependencies

Depends on duration, time_point, common_type, ratio, and config.

## Integration Points

Used by chrono formatting, ostream duration/time output, and user-facing time-of-day decomposition.

## Risks

Fractional width calculation, negative minimum-like durations, and recomposition precision are subtle. The helper does not constrain hours to a day, so formatters must decide how to display large hour counts.

## Test/Build Signals

Tests should cover positive and negative durations, fractional periods, precision width limits, recomposition, AM/PM helpers, CTAD, and constexpr behavior.
