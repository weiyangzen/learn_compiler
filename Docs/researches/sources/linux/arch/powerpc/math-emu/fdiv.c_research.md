# Research: sources/linux/arch/powerpc/math-emu/fdiv.c

## Purpose
Divides two double-precision operands in software and explicitly handles PowerPC invalid and divide-by-zero flag cases before packing the result.

## Important APIs/Data Structures
Important macros are `FP_DIV_D`, `FP_SET_EXCEPTION`, `__FPU_TRAP_P`, and `__FP_PACK_D`. The helper also inspects soft-fp classification fields such as `A_c` and `B_c` to detect `0/0`, `inf/inf`, and divisor-zero cases.

## Control Flow
After unpacking, the code raises `EFLAG_VXZDZ` for `0/0`, `EFLAG_VXIDI` for `inf/inf`, and `EFLAG_DIVZERO` for nonzero divided by zero. If divide-by-zero is trapped it returns immediately; otherwise it performs `FP_DIV_D`, packs the result, and returns the exception bitmap.

## Dependencies
Depends on soft-fp double support and the FPSCR trap predicate from `asm/sfp-machine.h`.

## Integration Points
Reached from `do_mathemu()` for `FDIV`.

## Risks
The explicit special-case handling must stay aligned with PowerPC FPSCR rules; changes in soft-fp classification semantics could silently alter which flags are raised before the divide runs.

## Test/Build Signals
Built only with full emulation; no direct test file in the subset.
