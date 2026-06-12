# Research: sources/linux/arch/m68k/lib/divsi3.S

## Purpose
This assembly file provides the signed 32-bit software division helper `__divsi3` for m68k CPUs lacking the required hardware arithmetic support.

## Important APIs/data structures
The main exported symbol is `__divsi3`. It uses the companion unsigned helper `__udivsi3` and preserves `d2` as temporary sign state.

## Control flow
The routine saves `d2`, normalizes the signs of dividend and divisor, tracks the resulting sign in `d2`, calls `__udivsi3` on absolute values, then negates the quotient if needed and restores `d2` before returning.

## Dependencies
It depends on toolchain label/register-prefix macros and on the existence of `__udivsi3`.

## Integration points
`arch/m68k/lib/Makefile` includes this object when `CONFIG_CPU_HAS_NO_MULDIV64` is enabled. `modsi3.S` and generic compiler-emitted arithmetic sequences rely on it.

## Risks
These helpers form part of the compiler runtime ABI. Any calling-convention or sign-handling bug would surface broadly across seemingly unrelated arithmetic code.

## Test/build signals
The key build signal is successful linkage of compiler-generated division calls. Runtime validation is correct signed division results, especially for negative operands.
