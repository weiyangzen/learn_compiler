# Research: sources/linux/arch/m68k/fpsp040/slogn.S
## Purpose
`slogn.S` is the natural-log kernel family for the FPSP library. It implements `log(x)` for normalized and denormalized inputs and `log1p(x)` for `log(1+x)`, using table-driven reduction for the common case and dedicated near-one approximations where cancellation would otherwise be severe.

## Important APIs/Data Structures
The exported symbols are `slognd`, `slogn`, `slognp1d`, and `slognp1`. Static data includes `BOUNDS1`, `BOUNDS2`, `LOGOF2`, numerous polynomial coefficients (`LOGA*`, `LOGB*`), constants like `one`, `zero`, `negone`, `TWO`, `LTHOLD`, and the large `LOGTBL` used for `1/F` and `log(F)` values. Scratch aliases such as `ADJK`, `X`, `F`, `KLOG2`, and `SAVEU` are mapped onto FPSP scratch slots.

## Control Flow
`slognd` normalizes a denormal operand manually, records the exponent adjustment in `ADJK`, writes the normalized value into scratch, and then falls into `LOGBGN`. `slogn` starts with a normalized finite, nonzero input, rejects negatives via `LOGNEG`, and then either takes `LOGNEAR1` when the value is close to one or `LOGMAIN` otherwise. `LOGMAIN` decomposes `x = 2^k * y`, chooses a nearby table value `F`, computes `u = (y-f)/f`, evaluates a polynomial for `log(1+u)`, adds `log(F)` and `k*log(2)`, restores user FPCR, and finalizes via `t_frcinx`. `slognp1` has its own near-zero shortcut, then either reuses `LOGMAIN` on `1+x` or a dedicated near-one transform using `u = 2z/(2+z)`, with extra care to preserve information when `1+z` is close to one but not exactly.

## Dependencies
The file imports `t_frcinx`, `t_extdnrm`, `t_operr`, and `t_dz`. It includes or assumes FPSP scratch layout for its many `.set` aliases. `satanh.S` and `slog2.S` call into this file as a subroutine layer.

## Integration Points
`do_func.S` dispatches `flogn` and `flognp1` here, while `slog2.S`, `slog10.S` logic in `slog2.S`, and `satanh.S` reuse its public entry points. The file is a central transcendental component, sharing final exception/result packaging with `kernel_ex.S`.

## Risks
The code is numerically and structurally dense: it mixes manual denormal normalization, table lookup, and multiple approximation regimes. Scratch-slot aliasing is heavy, and `slognp1` reuses internal log labels (`LP1CONT1`, `LP1CONT2`) in nontrivial ways, which increases the risk of subtle coupling bugs. Negative and zero handling also depend on precise branch ordering to choose `t_operr` versus `t_dz`.

## Test/Build Signals
The comments provide unusually rich algorithmic documentation, including special handling for values near one and for denormal inputs. The large `LOGTBL` plus multiple public entry points imply broad reuse and strong linkage expectations. There are no embedded tests, but the code structure follows the documented case split closely.
