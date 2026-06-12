# Research: sources/llvm-project/libcxx/include/__charconv/traits.h

## Purpose

Provides integer conversion traits shared by `from_chars` and `to_chars`, especially decimal width, chunk conversion, and overflow-aware reading.

## Important APIs and Data Structures

Defines `__itoa::__traits_base` specializations for <=32-bit, 64-bit, and 128-bit unsigned-like types; `__traits` with `digits`, `__read`, and inherited `__width`/`__convert`; `__mul_overflowed`; and `std::__complement`.

## Control Flow

Width functions use leading-zero estimates and powers-of-ten tables. `__read` consumes decimal chunks into two accumulators while checking multiplication overflow, allowing parsers to detect range errors without immediate wide arithmetic overflow.

## Dependencies

Depends on assertions, count-leading-zero helpers, charconv tables, base-10 conversion helpers, address helpers, unsigned traits, `<cstdint>`, and numeric limits.

## Integration Points

Central to optimized base-10 integer charconv. Formatting uses it to size and emit decimal strings; parsing uses it to read chunks and validate overflow.

## Risks

The 128-bit specialization and power-table indexing are particularly sensitive. Overflow detection must remain constexpr-friendly and accurate across mixed operand widths.

## Test/Build Signals

Tests should cover decimal width around powers of ten, chunk reads near type maxima, overflow detection, 128-bit paths, and consistency between parse(format(x)) and x.
