# Research: sources/linux/arch/arm/kernel/insn.c

## Purpose
Generates ARM or Thumb-2 branch instruction encodings for runtime text patching users such as jump labels and ftrace.

## Important APIs/Data Structures
Defines internal helpers `__arm_gen_branch_thumb2()` and `__arm_gen_branch_arm()`, and exports `__arm_gen_branch(unsigned long pc, unsigned long addr, bool link, bool warn)`.

## Control Flow
The Thumb-2 path computes split immediate fields `S/J1/J2/imm10/imm11`, validates the signed range, and composes a 32-bit Thumb branch. The ARM path computes a 24-bit PC-relative offset with the ARM PC bias and optional link bit. `__arm_gen_branch()` selects one backend based on `CONFIG_THUMB2_KERNEL`.

## Dependencies
Depends on ARM opcode composition macros from `asm/opcodes.h` and config selection for Thumb2 kernels.

## Integration Points
Used by runtime patchers like `jump_label.c` and `ftrace.c` to synthesize correct branch instructions without hardcoding encodings in each caller.

## Risks
Incorrect offset math or range checks would corrupt patched text and likely crash immediately when executed. The function returns zero on out-of-range branches, so callers must handle that case.

## Test/Build Signals
Range failures trigger `WARN_ON_ONCE` when `warn` is true. Successful users of dynamic patching are the practical runtime signal.
