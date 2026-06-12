# Research: sources/linux/arch/m68k/fpsp040/scosh.S
## Purpose
`scosh.S` implements hyperbolic cosine for normal and denormal inputs. It uses `exp(|x|)` for the common case, a scaled-exp reconstruction for large magnitudes near the overflow threshold, and shared overflow handling for huge inputs.

## Important APIs/Data Structures
The exported entry points are `scoshd` and `scosh`. The file defines constants `T1`, `T2`, and `TWO16380` to support the large-argument reconstruction. It imports `t_ovfl`, `t_frcinx`, and `setox`.

## Control Flow
`scoshd` returns `1` for denormal input, then deliberately creates an inexact path through `t_frcinx`. `scosh` checks `|x|` against two thresholds. In the common range it computes `exp(|x|)`, halves it, adds the reciprocal half-term `1/(2 exp(|x|))`, restores the user FPCR, and finishes via `t_frcinx`. For intermediate large arguments it subtracts the split `16381*log2` constant, calls `setox` on the reduced value, multiplies by `2^16380`, and finalizes. For huge arguments it clears the sign in the source slot and branches to `t_ovfl` so the shared overflow code returns positive infinity.

## Dependencies
The file relies on `setox.S` for the exponential kernel and on `kernel_ex.S` for inexact/overflow packaging. It does not include `fpsp.h` directly.

## Integration Points
`do_func.S` dispatches `fcosh` here. This file is also a client of `setox.S`, so it participates in the exponential-function subgraph of the FPSP library.

## Risks
The routine temporarily saves and restores `d1` around `setox`, so its behavior depends on that subroutine not disturbing the intended FPCR protocol. The large-argument split (`T1`/`T2`) is numerically delicate and any constant corruption would change the overflow boundary behavior. The huge-input path mutates the source operand sign bit in memory before delegating to overflow handling.

## Test/Build Signals
The file contains algorithm, accuracy, monotonicity, and cycle-count notes plus explicit threshold commentary for the overflow-adjacent ranges. The denormal, normal, big, and huge labels align directly with those comments. No standalone tests are embedded.
