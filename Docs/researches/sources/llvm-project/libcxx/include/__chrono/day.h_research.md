# Research: sources/llvm-project/libcxx/include/__chrono/day.h

## Purpose

Implements C++20 `chrono::day`, a small calendar day-of-month value type.

## Important APIs and Data Structures

Defines class `day` with increment/decrement, `+=`/`-= days`, explicit unsigned conversion, `ok`, equality, three-way comparison, day/days arithmetic, day difference, and `hash<chrono::day>`.

## Control Flow

Arithmetic converts through unsigned and `chrono::days`; validity is checked only by `ok()` and not enforced by construction or arithmetic.

## Dependencies

Depends on duration, comparison ordering, size_t, hash, and config.

## Integration Points

Used by month-day and year-month-day calendar composition, literals, formatting, ostream output, and hashing.

## Risks

The type permits invalid states by design. Consumers must call `ok()` before assuming dates are valid.

## Test/Build Signals

Tests should cover construction, invalid values, arithmetic, comparisons, hashing, C++20 availability, and interactions with `month_day`.
