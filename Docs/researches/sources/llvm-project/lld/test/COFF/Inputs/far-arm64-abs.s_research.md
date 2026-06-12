# Research: sources/llvm-project/lld/test/COFF/Inputs/far-arm64-abs.s

## Purpose
Defines absolute ARM64 symbols at distances chosen to exceed branch immediate ranges.

## Important APIs/Data Structures
Exports `too_far26`, `too_far19`, and `too_far14` as absolute values `0x08011000`, `0x00111000`, and `0x00021000`.

## Control Flow
Assembler emits absolute symbols; linker relocation tests reference them with branch-like relocations and expect range diagnostics or thunk behavior.

## Dependencies
Depends on assembly absolute symbol syntax and ARM64 COFF relocation tests.

## Integration Points
Used by COFF ARM64 range-checking tests.

## Risks
The numeric constants encode boundary conditions for 26-, 19-, and 14-bit ranges; changing them may stop triggering overflow.

## Test/Build Signals
Signals include successful assembly and expected linker range diagnostics.
