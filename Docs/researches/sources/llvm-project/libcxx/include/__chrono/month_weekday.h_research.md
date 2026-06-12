# Research: sources/llvm-project/libcxx/include/__chrono/month_weekday.h

## Purpose

Implements C++20 calendar compound types combining a month with an indexed or last weekday.

## Important APIs and Data Structures

Defines `month_weekday` and `month_weekday_last`, accessors, `ok`, equality, slash operators for `month`/`int` with `weekday_indexed` or `weekday_last`, and hash specializations.

## Control Flow

Construction stores component values; validity is the conjunction of component `ok()` checks. Slash operators provide calendar expression syntax without runtime normalization.

## Dependencies

Depends on month, weekday, size_t/hash, and config.

## Integration Points

Used by year-month-weekday composition, formatting, ostream output, and calendar expression APIs.

## Risks

Slash operator overloads must avoid ambiguous calendar expressions and preserve operand order semantics. Invalid component states remain possible.

## Test/Build Signals

Tests should cover all slash expression forms, valid/invalid components, equality, hashing, formatting, and C++20 gating.
