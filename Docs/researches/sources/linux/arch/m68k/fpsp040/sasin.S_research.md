# Research: sources/linux/arch/m68k/fpsp040/sasin.S
## Purpose
`sasin.S` implements `asin(x)` and a denormal-input variant for the FPSP transcendental library. It uses a square-root plus arctangent reduction for the interior of the domain and shared exception helpers at the boundaries.

## Important APIs/Data Structures
The exported entry points are `sasind` and `sasin`. The file defines `PIBY2` and imports `t_operr`, `t_frcinx`, `t_extdnrm`, and `satan`. Input and temporary reduced arguments are passed through the memory operand at `a0`; user FPCR state is propagated in `d1`.

## Control Flow
`sasind` immediately branches to `t_extdnrm`, reflecting the approximation `asin(x) ~= x` for denormal arguments in the FPSP framework. `sasin` loads `x`, checks `|x|` against `1`, and for `|x| < 1` computes `asin(x) = atan(x / sqrt((1-x)(1+x)))`. It saves/restores `fp2` around the reduction, writes the reduced argument back to `(%a0)`, calls `satan`, and finishes through `t_frcinx`. For `|x| >= 1`, it signals operand error when `|x| > 1`; otherwise it returns signed `pi/2` by multiplying the constant by `sign(x)` under the user FPCR and then routes through `t_frcinx`.

## Dependencies
The file depends on `satan.S` for the inverse-tangent kernel and on exception/result helpers from `kernel_ex.S`. It does not use `fpsp.h` directly, relying instead on the dispatcher’s `a0`/`d1` calling convention.

## Integration Points
This kernel is reached from `do_func.S` dispatch after operand classification. Its denormal path integrates with `kernel_ex.S`, and its main path composes directly with `satan.S`, making it part of the shared inverse-trigonometric stack.

## Risks
Like `sacos.S`, this routine overwrites the input slot before calling another kernel. The denormal fast path depends on `t_extdnrm` preserving the intended semantics for tiny arguments. The exact `|x| = 1` case uses a synthetic signed single-precision multiplier placed on the stack, which is compact but fragile if calling conventions or stack assumptions change.

## Test/Build Signals
The file contains detailed comments for algorithm, accuracy, monotonicity, and cycle cost. Separate `sasind` and `sasin` symbols plus clear cross-file xrefs provide straightforward linkage expectations. No explicit test harness exists; the internal branch structure aligns closely with the documented mathematical case split.
