# Research: sources/linux/arch/arm64/include/asm/bitrev.h

## Purpose
Implements architecture-specific bit-reversal helpers using the `rbit` instruction for 32-, 16-, and 8-bit values.

## Important APIs/Data Structures
- Functions and entry points: `__arch_bitrev32`, `__arch_bitrev16`, `__arch_bitrev8`.
- Important macros/constants: `__ASM_BITREV_H`.

## Control Flow
The flow is straightforward: `__arch_bitrev32()` executes `rbit`, and the smaller-width helpers reuse that result by shifting away the unwanted high bits.

## Dependencies
- Direct header dependencies are minimal; most value is in local constants or declarations.

## Integration Points
These helpers feed generic bit-reversal APIs that want a fast arm64 implementation instead of a software loop.

## Risks
Width assumptions are compact but subtle; a wrong shift or type promotion would produce valid-looking but incorrect byte/halfword reversals.

## Test/Build Signals
This is a header-only contract, so the main build signal is successful inclusion and use by arm64 translation units rather than a standalone test target.
