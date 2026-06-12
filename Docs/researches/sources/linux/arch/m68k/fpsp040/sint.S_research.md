# Research: sources/linux/arch/m68k/fpsp040/sint.S
## Purpose
`sint.S` implements integer-rounding operations for the FPSP package: `fint`, `fintrz`, and an internal helper used by decimal conversion. It handles large exact inputs, tiny values that round to signed zero or one, and the general case by unnormalizing, rounding, then renormalizing.

## Important APIs/Data Structures
The exported entry points are `sint`, `sintd`, `sintrz`, and `sintdo`. The file uses scratch word `L_SCR1` to store the active rounding mode, and it manipulates operand fields through `LOCAL_EX`, `LOCAL_HI`, `LOCAL_LO`, and `LOCAL_SGN`. Imported helpers include `dnrm_lp`, `nrm_set`, `round`, `t_inx2`, `ld_pone`, `ld_mone`, `ld_pzero`, `ld_mzero`, and `snzrinx`.

## Control Flow
`sint` records the user rounding mode; `sintrz` forces round-to-zero; `sintdo` is the same core algorithm but accepts `a0` directly. `sintd` handles extended denormals by mapping sign and rounding mode to the required exact result (`+/-0` or `+/-1`) and then setting inexact. The shared `sintexc` path converts the operand to internal format, checks exponent range, and branches to three cases: tiny magnitudes, large already-integral magnitudes, and the in-range fractional case. For in-range inputs it calls `dnrm_lp` to shift off fractional bits while returning guard/round/sticky bits in `d0`, calls `round`, then `nrm_set`, restores IEEE sign encoding, and returns the rounded integer in `fp0`.

## Dependencies
This file imports normalization/rounding helpers from `round.S`, inexact helpers from `kernel_ex.S`, and constant-loading helpers defined in `do_func.S`. It includes `fpsp.h` for operand layout.

## Integration Points
`do_func.S` dispatches `fint` and `fintrz` here, while other code such as decimal-conversion support reuses `sintdo`. The `round`/`nrm_set` contract ties this file closely to the common FPSP numeric backend.

## Risks
The algorithm relies on converting between IEEE and internal sign encodings around every path. The small-magnitude rounding matrix is compact but easy to regress because different modes flip between zero and one based on sign. `sintdo` shares most logic with the public entry points, so internal callers inherit the same assumptions about `a0`, scratch storage, and `USER_FPSR`.

## Test/Build Signals
The header comment lays out the exact case split and the denormal rounding table for all four rounding modes. Multiple `.global` entry points and heavy helper reuse make linker completeness important. There is no embedded unit-test logic.
