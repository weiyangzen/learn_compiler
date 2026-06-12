# Research: sources/linux/arch/x86/math-emu/div_Xsig.S

## Purpose
Implements division for 96-bit extended-significand (`Xsig`) values used by transcendental-function helpers in the software FPU emulator.

## Important APIs/Data Structures
The exported entry point is `div_Xsig(Xsig *a, Xsig *b, Xsig *dest)`. The code treats an `Xsig` as three 32-bit words (`XsigLL`, `XsigL`, `XsigH`) and uses a stack-resident accumulator/result workspace unless `NON_REENTRANT_FPU` is defined.

## Control Flow
The function halves the dividend to avoid overflow, performs staged long division to derive the top 32 bits, then the next 32 bits, and finally an approximated third 32-bit word. After each stage it subtracts the corresponding product from the accumulator and conditionally corrects the quotient if the estimate was low or high.

## Dependencies
Depends on `fpu_emu.h` for calling-convention macros and `exception.h` for `EXCEPTION`. Under `PARANOID`, internal consistency failures report `EX_INTERNAL|0x240..0x242`.

## Integration Points
This helper is called from higher-level polynomial code, notably `poly_2xm1.c`, through the prototype in `poly.h`. It is one of the numeric back ends that lets the emulator exceed plain 64-bit intermediate precision.

## Risks
The algorithm is intentionally approximate in the third word and relies on exact carry/borrow handling in handwritten assembly. Reentrancy also matters: the stack-local path is safe, but the optional static-storage mode would be unsafe under concurrent use.

## Test/Build Signals
No direct tests are present. Build signals are the assembler symbol export and the `PARANOID` internal bug traps, which act as runtime assertions for quotient-correction logic.
