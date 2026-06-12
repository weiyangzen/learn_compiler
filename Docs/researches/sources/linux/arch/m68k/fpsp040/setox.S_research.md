# Research: sources/linux/arch/m68k/fpsp040/setox.S
## Purpose
`setox.S` is the FPSP exponential kernel family. It implements `exp(x)` and `expm1(x)`, with denormal-entry shims, polynomial approximations for small reduced arguments, table-driven reconstruction for the normal range, and shared overflow/underflow exits for extreme inputs.

## Important APIs/Data Structures
The exported entry points are `setoxd`, `setox`, `setoxm1d`, and `setoxm1`. The file defines many coefficients and tables, notably `L2`, `EXPA*`, `EM1A*`, `EM1B*`, `EXPTBL`, and extreme-value constants `HUGE`, `TINY`, `TWO140`, and `TWON140`. It aliases scratch storage such as `ADJFLAG`, `SCALE`, `ADJSCALE`, `SC`, and `ONEBYSC` onto FPSP scratch slots.

## Control Flow
For `exp(x)`, `setoxd` handles denormals by returning `1 +/- tiny` in user mode. `setox` splits into tiny, normal, big, and huge ranges. The normal path computes `N = int(x * 64/log2)`, decomposes `N` into a table index `J` and scale exponent `M`, reduces the argument by `N * log2/64`, evaluates a polynomial for `exp(R)-1`, reconstructs `2^(J/64) * exp(R)`, optionally applies an adjustment scale near the upper range, restores user FPCR, and finalizes through `t_frcinx`. The huge path chooses `t_unfl` or `t_ovfl` based on sign. `setoxm1` follows a similar structure but uses different coefficients and reconstruction algebra optimized for `exp(x)-1`, with dedicated very-small and large-negative fallbacks.

## Dependencies
The visible imports are `t_frcinx`, `t_extdnrm`, `t_unfl`, and `t_ovfl`. The file uses FPSP scratch slots from `fpsp.h` implicitly through those aliases. Other kernels such as `scosh.S` call `setox` as a subroutine.

## Integration Points
`do_func.S` dispatches `fetox` and `fetoxm1` here, and `scosh.S` reuses `setox` for its main computation. Shared exception helpers from `kernel_ex.S` handle underflow, overflow, denormal-return, and final inexact signaling.

## Risks
This is a numerically dense file with many split constants, table lookups, and special-case ranges. It also uses several scratch overlays simultaneously, so assumptions about available workspace from `fpsp.h` are critical. Because other transcendental kernels call `setox` as a subroutine, register and FPCR side effects are especially sensitive.

## Test/Build Signals
The file exposes multiple public entry points and a large coefficient/table surface, which makes link completeness important. Comments in the visible code label explicit step numbers and case splits, providing a strong trace to the intended algorithm. There is no direct self-test code.
