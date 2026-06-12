# Research: sources/llvm-project/libc/test/src/__support/integer_to_string_test.cpp

## Purpose
Exercises `IntegerToString` formatting across signed, unsigned, fixed-width, custom-radix, and big-integer inputs. The file is a regression suite for exact textual output, sign handling, padding, prefixes, uppercase digits, and buffer-size failure behavior.

## Important APIs/Data Structures
Uses `LIBC_NAMESPACE::IntegerToString<T, Radix>`, `BigInt<256, ...>`, `UInt<256>`, `UInt128`, `cpp::span`, and `cpp::string_view`. Radix policy types include `Dec`, `Hex`, `Oct`, `Bin`, `Custom<36>`, `WithWidth`, `WithPrefix`, `WithSign`, and `Uppercase`.

## Control Flow
Each `TEST` instantiates a formatter type and compares `buffer.view()` with expected strings through the local `EXPECT` macro. Later tests call `format_to` directly to validate success and failure when caller-provided buffers are too small.

## Dependencies
Depends on libc support headers for big integers, integer literals, spans, string views, limits, and `integer_to_string.h`, plus `test/UnitTest/Test.h`.

## Integration Points
Protects formatting behavior used by printf-style paths and any libc code that needs stack/local integer-to-text conversion without the public stdio layer.

## Risks
Important risks are two's-complement interpretation outside decimal, minimum signed-value negation, compile-time policy combinations, large `BigInt` limb ordering, and accidental buffer overrun in `format_to`.

## Test/Build Signals
Successful build requires template instantiations for many integer widths and radix policies. Runtime signal is exact string equality, including max/min values and explicit failure for insufficient destination capacity.
