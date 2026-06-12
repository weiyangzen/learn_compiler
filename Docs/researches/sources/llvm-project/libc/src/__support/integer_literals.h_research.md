# Research: sources/llvm-project/libc/src/__support/integer_literals.h

## Purpose
Provides user-defined literals and parsers for constructing unsigned native and big integer constants at compile time.

## Important APIs/Data Structures
- `_u8`, `_u16`, `_u32`, and `_u64` cast unsigned long long literals to fixed-width integer types.
- `_u96`, `_u128`, and `_u256` parse string literals into libc `UInt<N>` types.
- `parse_bigint<T>` parses optional sign and base prefixes into a chosen big-int/native type.

## Control Flow
- `DigitBuffer<T, base>` validates digits, ignores apostrophe separators, and calls `__builtin_unreachable` for invalid or too-long literals during constant evaluation.
- Base detection supports decimal, `0b` binary, and `0x` hexadecimal prefixes.
- Big-int binary/hex parsing consumes word-sized chunks for efficiency; decimal parsing uses repeated accumulate.

## Dependencies
- Depends on stdint proxy, numeric limits, `ctype_utils.h`, attributes/config, `UInt128`, and `<stddef.h>`.
- Relies on libc `UInt<N>` APIs for arithmetic and construction from word arrays.

## Integration Points
- Used by tests and compile-time constants requiring exact-width values above native integer size.
- Provides uniform literal types that avoid test-framework type mismatch issues.

## Risks
- Invalid literals intentionally reach unreachable code rather than a readable static assertion.
- The decimal buffer digit capacity uses an approximation and must remain sufficient for the supported type widths.

## Test/Build Signals
- Compile-time tests should cover prefixes, separators, invalid digits, maximum-width literals, signed `parse_bigint`, and overflow/too-many-digit rejection.
- Runtime is mostly irrelevant; constexpr evaluation is the primary build signal.
