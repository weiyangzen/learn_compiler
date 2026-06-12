# Research: sources/linux/arch/loongarch/kernel/unaligned.c

## Purpose
This file emulates misaligned LoongArch load/store instructions in software when hardware raises an unaligned-access fault. It handles both integer and floating-point forms, updates performance/debug accounting, and converts unrecoverable cases into `SIGSEGV` or `SIGBUS`.

## Important APIs/Data Structures
`emulate_load_store_insn(struct pt_regs *regs, void __user *addr, unsigned int *pc)` is the main entry point. It decodes `union loongarch_instruction`, uses `unaligned_read()`/`unaligned_write()` from the arch lib helpers, touches `struct pt_regs`, and accesses thread FPU state through `current->thread.fpu` when the current task is not the live FPU owner.

## Control Flow
The handler fetches the trapped instruction with `__get_inst()`, classifies opcode families (`reg2i12`, `reg2i14`, `reg3`) into size/sign/write/FP modes, validates user accessibility, then performs the emulated access. Successful reads write back to a GPR or FPR, successful writes pull the source value from the register file, and both paths finish with `compute_return_era(regs)`. Faults first try `fixup_exception(regs)` and otherwise kill the task or panic the kernel path.

## Dependencies
The implementation depends on LoongArch instruction layout helpers from `<asm/inst.h>`, branch/return-address helpers from `<asm/branch.h>`, FPU ownership helpers from `<asm/fpu.h>`, and exception-safe user access helpers in `access-helper.h`. It also reports `PERF_COUNT_SW_EMULATION_FAULTS` and optionally exposes counters through `debugfs`.

## Integration Points
This is part of the architecture exception path for unaligned traps and relies on the assembly helpers in `arch/loongarch/lib/unaligned.S` for bytewise safe access. It also interacts with task signal delivery, kernel exception fixups, and the lazy FPU state model.

## Risks
Correctness depends on opcode decoding staying aligned with the ISA; a missing opcode mapping falls through to `SIGBUS`. The FPR save/restore switch statement is intentionally exhaustive but fragile to architectural register-layout changes. Kernel-mode faults that are not covered by exception tables go straight to `die_if_kernel()`.

## Test/Build Signals
`CONFIG_DEBUG_FS` adds `unaligned_instructions_user` and `unaligned_instructions_kernel` counters under `arch_debugfs_dir`, which is the main runtime signal for coverage. Successful builds implicitly require matching instruction definitions and the unaligned assembly helpers to remain in sync.
