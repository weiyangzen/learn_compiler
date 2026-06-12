# Research: sources/linux/arch/arm/kernel/iwmmxt.S

## Purpose
Implements lazy iWMMXt (Concan) coprocessor context management for ARM XScale-class CPUs, including undefined-instruction activation and save/restore across task switches.

## Important APIs/Data Structures
Exports `iwmmxt_undef_handler`, `iwmmxt_task_enable`, `iwmmxt_task_disable`, `iwmmxt_task_copy`, `iwmmxt_task_restore`, `iwmmxt_task_switch`, and `iwmmxt_task_release`. Maintains `concan_owner` and uses the `TI_IWMMXT_STATE` save area plus helper macros from `iwmmxt.h`.

## Control Flow
Undefined iWMMXt instructions trap into `iwmmxt_undef_handler`, which routes to `iwmmxt_task_enable()` for lazy ownership acquisition. That routine enables CP0/CP1 access, saves the previous owner’s state if needed, records the new owner, and reloads its register set. Other helpers explicitly disable/save current ownership, copy task state, restore state, switch ownership, or release it during task teardown.

## Dependencies
Depends on generated thread-info offsets, ARM coprocessor access registers, and opcode macros in `iwmmxt.h`.

## Integration Points
Backs user-thread iWMMXt enablement selected from `elf.c`, task-switch code, and debugger/suspend flows that need the coprocessor state materialized in memory.

## Risks
This is privileged lazy-FPU-style state management; races or ownership mistakes corrupt userspace register state. It also manipulates coprocessor access enable bits directly in sensitive exception contexts.

## Test/Build Signals
Successful execution of iWMMXt user tasks, correct preservation across context switches, and clean disable/restore behavior for debugging or suspend are the relevant runtime signals.
