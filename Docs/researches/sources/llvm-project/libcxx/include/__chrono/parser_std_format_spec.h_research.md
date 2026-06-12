# Research: sources/llvm-project/libcxx/include/__chrono/parser_std_format_spec.h

## Purpose

Parses chrono-specific portions of `std::format` format specifications and validates requested fields against available chrono data.

## Important APIs and Data Structures

Defines `__format_spec::__fields_chrono_fractional`, `__fields_chrono`, enum `__flags`, validation helpers for second/minute/hour/date/weekday/duration/time-zone availability, and class template `__parser_chrono<_CharT>`.

## Control Flow

The parser first parses standard format fields, then scans chrono specs beginning with `%`. Each conversion specifier validates that the target value supplies the requested field and records flags in the underlying format parser for later formatting.

## Dependencies

Depends on format parser internals, format errors, string formatter support, config, and localization gates.

## Integration Points

Used by chrono formatter specializations to parse format strings before `formatter.h` performs actual output.

## Risks

Invalid spec diagnostics and validation must be precise. Missing a validation path can allow nonsensical formatting; over-validating rejects standard-legal chrono specs.

## Test/Build Signals

Tests should cover all chrono conversion specifiers, E/O modifiers, malformed specs, field validation for each chrono type, wide-character parsing, and localization-gated builds.
