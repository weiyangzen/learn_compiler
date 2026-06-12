# Research: sources/linux/arch/sh/kernel/cpu/sh2a/fpu.c

## Purpose
Initializes and restores SH floating-point task state on demand, including the trap path that allocates and loads per-task FPU state.

## Important APIs/Data Structures
- Function `save_fpu()`.
- Function `restore_fpu()`.
- Function `denormal_mulf()`.
- Function `mult64()`.
- Function `rshift64()`.
- Function `denormal_muld()`.
- Function `denormal_subf1()`.
- Function `denormal_addf1()`.

## Control Flow
First use enters through the FPU trap handler, checks that the fault came from user mode, allocates task xstate lazily if needed, grabs the live FPU, and restores task state. `init_fpu()` also handles the no-hardware-FPU case by preparing the soft-float layout.

## Dependencies
- Includes <linux/sched/signal.h>
- Includes <linux/signal.h>
- Includes <asm/processor.h>
- Includes <asm/io.h>
- Includes <asm/fpu.h>
- Includes <asm/traps.h>

## Integration Points
- Connects architecture trap handling to per-task extended state management.

## Risks
This path mixes trap context, scheduler state, and lazy allocation. Any bug can leak FPU state between tasks, kill the wrong task, or fault in kernel mode.

## Test/Build Signals
- Build signal is successful compilation and linkage into the selected SH kernel configuration.
- Correct trap, signal, and context-switch behavior for floating-point workloads is the runtime signal.
