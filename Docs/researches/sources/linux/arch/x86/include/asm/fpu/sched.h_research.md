# Research: sources/linux/arch/x86/include/asm/fpu/sched.h

## Purpose
Defines scheduler-facing FPU context-switch helpers and declarations for task FPU drop, clone, and thread flush operations.

## Important APIs/Data Structures
- Exported or inline routines: `save_fpregs_to_fpstate`, `fpu__drop`, `fpu_flush_thread`
- Key data structures: structs `fpu`.
- Important macros/constants: `_ASM_X86_FPU_SCHED_H`

## Control Flow
`switch_fpu()` checks whether the outgoing task still owns live fpregs, saves them if necessary, sets `TIF_NEED_FPU_LOAD`, records `last_cpu`, and emits tracepoints so the next user return can restore lazily.

## Dependencies
- Direct includes: `<linux/sched.h>`, `<asm/cpufeature.h>`, `<asm/fpu/types.h>`, `<asm/trace/fpu.h>`.
- Build signal from the file itself: approximately 55 lines of declarations/macros, which indicates this header is mostly declarative.

## Integration Points
Used during context switch and task lifecycle code to lazily save FPU registers into `struct fpu`, track `TIF_NEED_FPU_LOAD`, and optimize same-CPU returns to userspace.

## Risks
This path sits exactly on the task-switch boundary. Errors lead to cross-task register leakage, stale lazy-load flags, or corrupted restore ownership.

## Test/Build Signals
- Compile-time signal: this header must type-check against its direct includes and any configuration-guarded stubs or declarations it exposes.
- Runtime signal: correctness is inferred from the subsystems that include it, because the header itself mostly defines interfaces, constants, inline helpers, or data layout rather than standalone execution.
