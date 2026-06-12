# Research: sources/llvm-project/libc/src/__support/high_precision_decimal.h

## Purpose
Implements a shared libc/libc++ high-precision decimal parser/manipulator used in decimal-to-floating conversion fallback paths.

## Important APIs/Data Structures
- `RoundDirection` defines Up, Down, and Nearest rounding modes.
- `constants<char>` and `constants<wchar_t>` provide decimal syntax markers and `inf`/`nan` strings.
- `HighPrecisionDecimal` parses a decimal string, supports binary `shift`, and rounds to unsigned integer type `T`.

## Control Flow
- Construction reads digits and one decimal point, trims leading/trailing zeroes, parses optional decimal exponent, clamps extreme decimal-point values, and tracks truncation after 800 stored digits.
- `left_shift` and `right_shift` perform digitwise decimal shifts by powers of two in chunks limited by `MAX_SHIFT_AMOUNT`.
- `should_round_up` implements round-to-nearest-even and respects truncation for halfway cases.

## Dependencies
- Depends on stdint proxy, libc numeric limits, `ctype_utils.h`, config, `str_to_integer.h`, and `wctype_utils.h`.
- The header warns that it is shared with libc++, so dependencies and interface changes are constrained.

## Integration Points
- Used by string-to-float code when fast algorithms cannot decide a rounded result.
- The exposed testing accessors support focused validation of digit buffers and decimal point tracking.

## Risks
- Shared libc/libc++ status makes API and dependency changes high coordination cost.
- Parsing assumes the input starts at numeric content and does not consume leading spaces.
- Digit buffer truncation and rounding behavior must remain consistent for very long decimals.

## Test/Build Signals
- Tests should cover char and wchar_t input, multiple decimal points, exponent overflow clamps, left/right shifts, truncation, and round-to-even halfway cases.
- Build checks should ensure this header remains viable in libc++ target environments.
