# Research: sources/llvm-project/libcxx/include/__chrono/monthday.h

## Purpose

Implements C++20 month/day calendar compound types, including last-day-of-month expressions.

## Important APIs and Data Structures

Defines `month_day`, `month_day_last`, accessors, `ok`, equality, `<=>`, slash operators for month/day/int/last combinations, and hash specializations.

## Control Flow

`month_day::ok()` validates month and the maximum day for that month, allowing February 29 independent of a specific year. `month_day_last` validity depends only on the month.

## Dependencies

Depends on calendar `last_spec`, day, month, comparisons, size_t/hash, and config.

## Integration Points

Used by year-month-day composition, `last` calendar syntax, formatting, ostream output, and hashing.

## Risks

Month-specific day validation, especially February 29, must match standard calendar rules. Slash overloads must preserve expression syntax without accidental conversions.

## Test/Build Signals

Tests should cover month lengths, February 29, invalid days/months, `last` expressions, comparisons, hashing, formatting, and older-mode absence.
