# Research: sources/linux/arch/m68k/fpsp040/scale.S
## Purpose
`scale.S` emulates the `fscale` instruction, returning the destination operand multiplied by a power-of-two scale derived from the source operand. It handles bounded source exponents directly, but delegates extreme cases to shared underflow/overflow helpers.

## Important APIs/Data Structures
The exported entry point is `.global sscale`. The file defines `SRC_BNDS`, the source-exponent range accepted for direct scaling. It uses `FPTEMP` for the destination operand, `ETEMP` for the source operand, scratch words `L_SCR1` and `L_SCR2`, and status fields like `STORE_FLG`, `USER_FPSR`, `DTAG`, and `FPCR_MODE`.

## Control Flow
`sscale` clears FPCR traps, extracts the destination exponent/sign, and checks whether the source exponent lies within the accepted `2^14`-scale bound. If the source is too small, it either returns the destination unchanged or routes denormal destinations through `t_resdnrm` with underflow marked. For in-range sources, it converts the source to an integer using round-to-zero, adds that integer to the destination exponent, and branches among normal result, denormal result, or overflow. Denormal and catastrophic-underflow paths shift the mantissa right manually, compute sticky/inexact state, respect directed rounding modes when zero is produced, and hand off to `t_resdnrm` or `t_unfl`. Overflow copies the result candidate into `ETEMP` and branches to `t_ovfl2`.

## Dependencies
The file imports `t_ovfl2`, `t_unfl`, `round`, and `t_resdnrm`, and includes `fpsp.h` for its frame fields. It assumes the destination operand is already in `FPTEMP` and the source in `ETEMP`.

## Integration Points
`do_func.S` dispatches `fscale` here. The file integrates with the shared exception machinery in `kernel_ex.S` and with result-denormal handling through `t_resdnrm`. Its use of `USER_FPCR` and `FPCR_MODE` ties it into the common FPSP precision/rounding contract.

## Risks
This file manually edits exponents and shifts mantissas, which is inherently error-prone around denormal boundaries and directed-rounding zero cases. It also reuses scratch storage for sign and sticky bookkeeping, so partial-path exits must preserve invariants carefully. The conversion of the source operand to integer via hardware FP instructions assumes the earlier preprocessing already guaranteed a valid source class.

## Test/Build Signals
The source comments state the intended high-level behavior and identify `sscale` specifically as the unimplemented-instruction handler entry. The explicit bounds table, named underflow/overflow labels, and multiple calls into shared exception helpers are strong behavioral signals. There is no dedicated test code in the file.
