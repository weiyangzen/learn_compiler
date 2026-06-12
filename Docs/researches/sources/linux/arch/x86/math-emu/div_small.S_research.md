# Research: sources/linux/arch/x86/math-emu/div_small.S

## Purpose
Provides a simple assembly helper for dividing a 64-bit integer by a 32-bit integer and returning the remainder.

## Important APIs/Data Structures
The public API is `unsigned long FPU_div_small(unsigned long long *x, unsigned long y)`. It operates in place on the 64-bit value pointed to by `x`, storing the quotient back and returning the remainder in `%eax`.

## Control Flow
The routine loads the high 32 bits of the dividend, divides by the 32-bit denominator, stores the high quotient word, then repeats with the low 32 bits using the previous remainder in `%edx`. It exits with the updated quotient in memory and final remainder as the function result.

## Dependencies
Uses the calling-convention macros from `fpu_emu.h` and ordinary 32-bit x86 `divl` semantics.

## Integration Points
This helper is part of the emulator's low-level arithmetic toolbox. It is declared in `fpu_emu.h` and can be used by higher-level normalization, conversion, or polynomial routines that need exact small-divisor division.

## Risks
`divl` faults on zero divisors and has strict overflow behavior, so callers must validate `y`. Because the routine mutates the dividend in place, misuse can silently destroy the original operand.

## Test/Build Signals
No tests are embedded. Successful subsystem linkage against the declaration in `fpu_emu.h` is the main build signal.
