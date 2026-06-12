# Research: sources/linux/arch/powerpc/math-emu/fcmpo.c

## Purpose
Implements ordered floating-point compare, updating both FPSCR condition bits and the destination CR field while raising invalid compare on NaN inputs.

## Important APIs/Data Structures
Key APIs are `FP_CMP_D`, `FP_SET_EXCEPTION(EFLAG_VXVC)`, direct updates to `__FPU_FPSCR`, and CR field insertion through the passed `u32 *ccr`. The `code[4]` table maps compare outcomes into PowerPC CR/FPSCR encoding bits.

## Control Flow
The helper unpacks both doubles, explicitly raises `VXVC` if either operand is NaN, computes the compare code, writes the compare result into FPSCR field bits and the selected CR field, and returns accumulated exception bits.

## Dependencies
Depends on soft-fp double support plus direct FPSCR access from `asm/sfp-machine.h`.

## Integration Points
Dispatched by `math.c` for `FCMPO`.

## Risks
The ordered-vs-unordered NaN distinction is the critical semantic detail; if the explicit NaN invalid check drifts, callers will still get a compare code but the exception model will be wrong.

## Test/Build Signals
Built in full emulation mode.
