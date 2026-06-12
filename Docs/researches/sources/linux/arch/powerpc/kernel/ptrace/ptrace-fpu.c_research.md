# Research: sources/linux/arch/powerpc/kernel/ptrace/ptrace-fpu.c

## Purpose
`ptrace-fpu.c` implements word-oriented floating-point register access for legacy `PTRACE_PEEKUSR` / `PTRACE_POKEUSR` style operations.

## Important APIs/Data Structures
- `ptrace_get_fpr(struct task_struct *child, int index, unsigned long *data)`
- `ptrace_put_fpr(struct task_struct *child, int index, unsigned long data)`
- Uses `child->thread.fp_state` and, on non-PPC32 VSX-free layouts, `TS_FPR()` accessors.

## Control Flow
- Both entry points reject indices above `PT_FPSCR`.
- If FPU register storage exists, they flush live FP state with `flush_fp_to_thread(child)`.
- For register slots before `PT_FPSCR`, PPC32 treats the index as a 32-bit word offset into `fpr[]`; non-PPC32 copies a full `long` to or from `TS_FPR(fpidx)`.
- The final slot maps to `fpscr`.
- If FPU regs are not configured, reads return zero and writes become no-ops.

## Dependencies
- Depends on `CONFIG_PPC_FPU_REGS`, `CONFIG_PPC32`, and `flush_fp_to_thread()`.
- Called from the legacy ptrace dispatcher rather than the regset layer.

## Integration Points
- `ptrace.c` and `ptrace32.c` use these helpers for the old USER-area register indexing ABI.
- The file complements, rather than replaces, `fpr_get()` / `fpr_set()` in the regset backends.

## Risks
- PPC32 indexing semantics are intentionally odd because the ABI addresses FPRs as 32-bit words.
- This file assumes PPC32 and VSX are not combined, a condition later enforced by `pt_regs_check()` in `ptrace.c`.

## Test/Build Signals
- Build-time conditionals fully define behavior in FPU-present versus FPU-absent builds.
- The main correctness signal is ABI compatibility with old ptrace register numbering, especially around `PT_FPSCR`.
