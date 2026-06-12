# Research: sources/linux/arch/x86/math-emu/fpu_etc.c

## Purpose
Implements a small group of x87 miscellaneous single-operand instructions: change sign, absolute value, test, and examine.

## Important APIs/Data Structures
The file exports `FPU_etc()`, which dispatches through `fp_etc_table[]` to `fchs`, `fabs`, `ftst_`, `fxam`, or an illegal-op stub. It operates on `FPU_REG *st0_ptr` plus the decoded tag for `st(0)`.

## Control Flow
`FPU_etc()` indexes `fp_etc_table[]` by `FPU_rm`. Each handler first distinguishes empty/zero/valid/special tags, then sets status flags or modifies the sign bit as required. `ftst_` and `fxam` are mostly status-word generation logic with denormal/NaN/infinity special cases.

## Dependencies
Depends on emulator stack/tag helpers, `status_w.h` condition-code macros, `exception.h` for fault signaling, and constants from `reg_constant.h`.

## Integration Points
Called from the register-instruction dispatch table in `fpu_entry.c`. It is one of the small opcode families that turn `FPU_rm` into a second-level suboperation.

## Risks
These instructions look simple but their entire value is exact status-word behavior. Subtle mistakes in condition-code bits or denormal/NaN handling would break compatibility with x87 consumers that inspect flags rather than data.

## Test/Build Signals
No direct tests are present. Build signals are the explicit function-pointer table and `PARANOID` internal error path for impossible tag cases.
