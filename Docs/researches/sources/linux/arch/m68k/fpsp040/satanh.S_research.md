# Research: sources/linux/arch/m68k/fpsp040/satanh.S
## Purpose
`satanh.S` implements inverse hyperbolic tangent for normal and denormal inputs. It reduces interior-domain values to `log1p`, while using shared divide-by-zero and operand-error helpers for the singular and out-of-domain cases.

## Important APIs/Data Structures
The exported entry points are `satanhd` and `satanh`. The file imports `t_dz`, `t_operr`, `t_frcinx`, `t_extdnrm`, and `slognp1`. Inputs are passed in memory at `a0`, with the user FPCR snapshot in `d1`.

## Control Flow
`satanhd` delegates denormal input to `t_extdnrm`. `satanh` compares `|x|` with `1`. For `|x| < 1`, it computes `y = |x|`, `z = 2y/(1-y)`, stores a signed `1/2` factor on the stack, overwrites the operand slot with `z`, clears FPCR effects before calling `slognp1`, restores the user FPCR, multiplies the result by `sign(x)/2`, and finalizes via `t_frcinx`. For `|x| >= 1`, it branches to operand error when `|x| > 1`, otherwise falls through to `t_dz` so `atanh(+/-1)` reports signed infinity and divide-by-zero.

## Dependencies
The file depends directly on `slognp1` from `slogn.S` and on exception/result helpers in `kernel_ex.S`. It uses no `fpsp.h` locals directly.

## Integration Points
This kernel is part of the shared transcendental dispatch path from `do_func.S`. It composes with `slogn.S` for its main reduction and relies on `kernel_ex.S` for singular endpoint handling and final inexact signaling.

## Risks
The routine temporarily overwrites the source operand and uses the stack for a signed half-factor, so it assumes a stable subroutine contract with `slognp1`. The singular endpoint behavior is indirect because it depends on `t_dz` interpreting the source sign in the expected way. Any FPCR mismatch around the `slognp1` call would affect both accuracy and exception behavior.

## Test/Build Signals
The header documents the algorithm, accuracy, and monotonicity clearly, and the label structure matches that case split. The use of shared helper symbols (`slognp1`, `t_dz`, `t_operr`) makes linkage requirements explicit. No standalone tests appear in the file.
