# Research: sources/linux/arch/m68k/fpsp040/sacos.S
## Purpose
`sacos.S` implements `acos(x)` for the FPSP library, including a denormal-input entry point. It covers the standard `|x| < 1` reduction, the exact `x = +/-1` endpoints, and invalid-operation handling for `|x| > 1`.

## Important APIs/Data Structures
The exported entry points are `sacosd` and `sacos`. The file defines extended constants `PI` and `PIBY2`. It uses imported helpers `t_operr`, `t_frcinx`, and `satan`. Inputs arrive through `a0`, and the user FPCR snapshot is passed in `d1` so the code can temporarily change rounding/trap state when calling `satan`.

## Control Flow
`sacosd` handles denormal input by restoring user mode/precision and returning `pi/2`, then forces the inexact path with `t_frcinx`. `sacos` loads `x`, compares `|x|` against `1`, and takes the common path `acos(x) = 2 * atan(sqrt((1-x)/(1+x)))` when `|x| < 1`. That path overwrites the operand slot with the reduced argument, clears FPCR effects before calling `satan`, restores the user FPCR, doubles the result, and finalizes through `t_frcinx`. For `|x| >= 1`, the code branches to `ACOSBIG`, returns operand error when `|x| > 1`, returns exact zero for `x = +1`, and returns `pi` with an induced inexact side effect for `x = -1`.

## Dependencies
The file imports `t_operr`, `t_frcinx`, and `satan`. It does not include `fpsp.h` because it uses only the `a0` operand pointer and `d1` FPCR snapshot contract established by the dispatcher.

## Integration Points
`do_func.S` or its jump tables dispatch `facos` here after operand preparation. The file delegates inverse-tangent evaluation to `satan.S` and uses kernel exception helpers to turn endpoint and out-of-domain cases into uniform FPSP results/status.

## Risks
The routine overwrites the input slot in memory before calling `satan`, so callers must not depend on the original operand still being present. The `x = -1` path deliberately triggers inexact status via an extra add, which is subtle and easy to break if FPCR handling changes. Accuracy also depends on `satan` preserving the expected reduced-argument contract.

## Test/Build Signals
The header comments document the algorithm, expected accuracy, monotonicity, and rough cycle count. Distinct denormal and normal entry points make build/link expectations explicit. There is no self-test code, but the branch structure mirrors the mathematical case split described in the comments closely.
