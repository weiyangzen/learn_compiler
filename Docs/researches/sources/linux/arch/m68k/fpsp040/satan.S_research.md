# Research: sources/linux/arch/m68k/fpsp040/satan.S
## Purpose
`satan.S` is the core `atan(x)` kernel for the FPSP library. It handles denormal inputs, very small and very large magnitudes, and the main moderate-range approximation using a precomputed table of `atan(F)` and `1/F` values.

## Important APIs/Data Structures
The exported entry points are `satand` and `satan`. Large static data blocks define polynomial coefficients (`ATANA*`, `ATANB*`, `ATANC*`), bounds (`BOUNDS1`), signed `pi/2` constants, tiny fallback values, and the large `ATANTBL` lookup table. The file also aliases FPSP scratch slots such as `X`, `ATANF`, and related mantissa offsets onto `FP_SCR1` and `FP_SCR2`.

## Control Flow
`satand` routes denormal input to `t_extdnrm`. `satan` loads the normalized finite input, stores a copy in scratch, and branches by magnitude: tiny values go to `ATANSM`, values in `[1/16,16)` use the table-driven `ATANMAIN` path, and large values go to `ATANBIG`/`ATANHUGE`. In the main path it decomposes `x` into a nearby table value `F`, computes `u = (x-F)/(1+xF)`, evaluates a polynomial approximation for `atan(u)`, and adds the stored `atan(F)`. The small and huge paths use odd-polynomial or reciprocal reductions with signed `pi/2`, then finish through `t_frcinx`.

## Dependencies
The visible imports are `t_extdnrm` and `t_frcinx`. The file includes `fpsp.h` to obtain scratch-slot offsets. It is itself a dependency for `sacos.S` and `sasin.S`.

## Integration Points
`do_func.S` dispatches `fatan` here directly, while `sacos.S` and `sasin.S` call this file as a subroutine on reduced arguments. The final status/result handoff goes through `t_frcinx`, giving `kernel_ex.S` responsibility for inexact/result packaging.

## Risks
The kernel depends on careful table indexing and scratch-slot reuse, so even minor offset errors would break approximation quality or sign handling. Because other kernels call `satan` as a subroutine after temporarily clearing FPCR state, any change in its register or scratch usage would have broad effects. The very large constant table also raises review risk because it is hard to validate manually.

## Test/Build Signals
The file documents algorithmic phases, accuracy, monotonicity, and performance ranges in detail. The presence of a large lookup table plus separate small/main/big entry regions indicates a numerically optimized implementation rather than a simple wrapper. There are no embedded tests, but the comments and label structure map cleanly onto the approximation strategy.
