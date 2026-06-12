# Research: sources/linux/arch/m68k/lib/modsi3.S

## Purpose
This file implements signed 32-bit remainder (`__modsi3`) in software for older m68k targets.

## Important APIs/data structures
The main exported symbol is `__modsi3`. It depends on `__divsi3` and, on non-ColdFire targets, `__mulsi3` to reconstruct `(a / b) * b`.

## Control flow
The routine loads dividend and divisor from the stack, calls `__divsi3` to obtain the signed quotient, multiplies the quotient back by the divisor, subtracts that product from the original dividend, and returns the remainder in `d0`.

## Dependencies
It depends on the software arithmetic helpers around it and on conditional use of `mulsl` for ColdFire.

## Integration points
`arch/m68k/lib/Makefile` pulls it in for CPUs lacking wide mul/div support. Compiler-generated modulus operations may call this routine directly.

## Risks
This helper inherits correctness requirements from both division and multiplication helpers. Any sign-rule mismatch will break language-level `%` semantics.

## Test/build signals
Build linkage of compiler-emitted modulus calls is the immediate signal. Runtime validation is correct signed remainder behavior across positive and negative inputs.
