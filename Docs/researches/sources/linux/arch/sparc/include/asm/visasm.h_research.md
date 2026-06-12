# Research: sources/linux/arch/sparc/include/asm/visasm.h

## Purpose
Provides VIS/FPU save-restore entry macros for SPARC64 assembly and a small C helper for safely entering VIS-assisted routines when FPU state may belong to the current task.

## Important APIs/Data Structures
- Assembly macros `VISEntry`, `VISExit`, `VISEntryHalf`, `VISExitHalf`, `VISEntryHalfFast()`, and `VISExitHalfFast` manage `%fprs` and branch to `VISenter` when lazy state handling is required.
- C helper `save_and_clear_fpu()` emits the same sequence inline for non-assembly callers.
- Prototype `int vis_emul(struct pt_regs *, unsigned int);` exposes the VIS emulation entry point.

## Control Flow
The normal entry sequence reads `%fprs`, checks `FPRS_FEF|FPRS_DU`, and if the FPU is already active jumps into `VISenter` to preserve/transition state before resuming at the local label. Exit paths clear `%fprs` to disable the FPU again. The fast half-entry variant only succeeds when the FPU is already enabled and otherwise branches to a caller-provided failure label.

## Dependencies
Depends on `<asm/pstate.h>` for `FPRS_*` bit definitions and `<asm/ptrace.h>` for register-state types used by `vis_emul()`.

## Integration Points
Used by SPARC assembly/C code that executes VIS instructions in kernel context, including emulation and optimized copy/crypto paths that must cooperate with lazy FPU state management.

## Risks
These macros hard-code register clobbers and trap-entry assumptions. Any caller that fails to preserve `%o5` across the half-entry/exit path or misuses the fast path can corrupt FPU state. Because the logic interacts with lazy FPU ownership, bugs are subtle and architecture-specific.

## Test/Build Signals
Header-only build signal: consumers either assemble or compile against it. There is no direct unit test hook; correctness is inferred from successful VIS callers and trap/emulation behavior.
