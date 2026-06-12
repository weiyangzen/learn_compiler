# Research: sources/linux/arch/riscv/kernel/asm-offsets.c

## Purpose
Generates build-time constants for RISC-V assembly code. The file emits offsets and sizes for task state, thread info, pt_regs, suspend state, KVM state, ftrace state, and SBI boot data so hand-written assembly can address C structures safely.

## Important APIs/Data Structures
- `asm_offsets()` is the only function and is invoked by the offsets build machinery.
- `OFFSET()`, `DEFINE()`, and `BLANK()` from `linux/kbuild.h` are the key emission macros.
- It references `task_struct`, `thread_info`, `pt_regs`, `__riscv_d_ext_state`, `sbi_hart_boot_data`, stack trace types, and suspend/KVM-related state.

## Control Flow
The function is a linear list of offset and size emissions guarded by config options such as `CONFIG_64BIT`, `CONFIG_FPU`, `CONFIG_RISCV_ISA_V`, `CONFIG_SHADOW_CALL_STACK`, `CONFIG_RISCV_USER_CFI`, and suspend/KVM settings. There is no runtime path; correctness is entirely in whether the generated constants match the compiled C layout.

## Dependencies
Depends on architecture headers for thread, ptrace, stack trace, suspend, KVM, and SBI boot structures plus generic scheduler and MM headers.

## Integration Points
Feeds generated `asm-offsets.h`, which is consumed by low-level files such as `entry.S`, `head.S`, `fpu.S`, `mcount*.S`, hibernate code, crash save code, and CPU boot paths in this subset.

## Risks
- Any structure layout drift without corresponding regeneration breaks trap entry, context switch, suspend, or tracing assembly.
- Config-guarded offsets mean disabled features remove symbols that assembly must also guard consistently.

## Test/Build Signals
- Marked with `COMPILE_OFFSETS`, so it is part of the special offsets-generation build path rather than runtime code.
- Heavy config coverage is the main signal: successful architecture builds across option combinations validate the emitted constants.
