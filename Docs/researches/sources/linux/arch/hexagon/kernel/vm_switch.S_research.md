# Research: sources/linux/arch/hexagon/kernel/vm_switch.S

## Purpose
This assembly file implements the Hexagon low-level context switch routine. It saves callee-preserved task state for the outgoing thread and restores it for the incoming thread before returning to the scheduler.

## Important APIs/Data Structures
The key symbol is `__switch_to`. The code relies on generated offsets from `asm-offsets.h` to access `struct hexagon_switch_stack` and task/thread fields at fixed positions.

## Control Flow
The routine stores the current task’s preserved registers into its switch stack or thread area, loads the next task’s saved values, updates the active stack and return state, and returns into the scheduler’s continuation. There is very little branching because the path is a deterministic save/restore sequence.

## Dependencies
It depends on `asm-offsets.h` and on the stack/task layout defined in C headers that `asm-offsets.c` reflects. It also assumes the scheduler enters with the standard `__switch_to` calling convention.

## Integration Points
`process.c` creates the stack and register layout that `__switch_to` later consumes, and blocked-task unwinding in `traps.c` or `stacktrace.c` depends on the same preserved-register conventions. This file is therefore central to task scheduling correctness.

## Risks
Context-switch bugs corrupt arbitrary task state and often manifest as random crashes far from the true source. Even a single wrong offset or preserved-register choice here can break every multitasking workload.

## Test/Build Signals
The immediate build signal is successful assembly against generated offsets. Runtime validation is broad: any successful scheduling, sleep/wakeup, or fork/exec workload depends on this routine preserving task state correctly.
