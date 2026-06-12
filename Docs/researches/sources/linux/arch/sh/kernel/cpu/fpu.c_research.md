# Research: sources/linux/arch/sh/kernel/cpu/fpu.c

## Purpose
Initializes and restores SH floating-point task state on demand, including the trap path that allocates and loads per-task FPU state.

## Important APIs/Data Structures
- Function `init_fpu()`.
- Function `__fpu_state_restore()`.
- Function `fpu_state_restore()`.
- Key local object `struct sh_fpu_hard_struct *fp = &tsk->thread.xstate->hardfpu;`.
- Key local object `struct sh_fpu_soft_struct *fp = &tsk->thread.xstate->softfpu;`.
- Key local object `struct task_struct *tsk = current;`.

## Control Flow
First use enters through the FPU trap handler, checks that the fault came from user mode, allocates task xstate lazily if needed, grabs the live FPU, and restores task state. `init_fpu()` also handles the no-hardware-FPU case by preparing the soft-float layout.

## Dependencies
- Includes <linux/sched/signal.h>
- Includes <linux/sched/task.h>
- Includes <linux/sched/task_stack.h>
- Includes <linux/slab.h>
- Includes <asm/processor.h>
- Includes <asm/fpu.h>
- Includes <asm/traps.h>
- Includes <asm/ptrace.h>

## Integration Points
- Connects architecture trap handling to per-task extended state management.

## Risks
This path mixes trap context, scheduler state, and lazy allocation. Any bug can leak FPU state between tasks, kill the wrong task, or fault in kernel mode.

## Test/Build Signals
- Build signal is successful compilation and linkage into the selected SH kernel configuration.
- Correct trap, signal, and context-switch behavior for floating-point workloads is the runtime signal.
