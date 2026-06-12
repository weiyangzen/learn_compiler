# Research: sources/linux/arch/m68k/lib/mulsi3.S

## Purpose
This assembly file implements signed 32-bit multiplication (`__mulsi3`) in software for m68k CPUs without suitable native support.

## Important APIs/data structures
The main exported symbol is `__mulsi3`. It uses 16-bit partial products in `d0` and `d1` and conditional addition behavior for ColdFire versus classic cores.

## Control flow
The routine multiplies cross terms of the two 32-bit operands as 16-bit halves, accumulates them into the high half of the result, multiplies the upper halves, and returns the composed 32-bit product in `d0`.

## Dependencies
It depends on toolchain macro wrappers for symbol/register naming and on architecture differences around `addw` versus `addl`.

## Integration points
`modsi3.S` can call it to reconstruct remainder values, and compiler-generated multiplication calls use it when the hardware/runtime configuration requires software helpers.

## Risks
Because the algorithm is hand-written and optimized around register-level partial products, arithmetic edge cases or CPU-specific instruction semantics are the main risk.

## Test/build signals
The key signals are correct linkage and correct integer multiplication results on CPUs that need the helper.
