# Research: sources/linux/arch/arm/include/asm/bitrev.h

## Purpose
Implements fast ARM32 bit-reversal helpers using the `rbit` instruction.

## Important APIs/data structures
- `__arch_bitrev32()`, `__arch_bitrev16()`, `__arch_bitrev8()`.

## Control flow
`__arch_bitrev32()` performs a single `rbit` instruction on a 32-bit value. The 16-bit and 8-bit helpers reuse the 32-bit reversal and shift down to the desired width.

## Dependencies
Depends on an ARM architecture level and compiler/assembler combination that supports `rbit`.

## Integration points
Serves as the architecture-specific backend for generic bit-reversal helpers used by networking, crypto, or bitmap code that wants fast reversal.

## Risks
This is simple, but it assumes `rbit` availability on the configured minimum architecture. Width-specific helpers rely on the shift convention matching the generic API expectations.

## Test/build signals
Build signal is successful inline assembly expansion. Runtime validation is straightforward through any caller comparing reversed bit patterns.
