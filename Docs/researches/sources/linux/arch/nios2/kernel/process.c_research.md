# Research: sources/linux/arch/nios2/kernel/process.c

## Purpose
This translation unit implements task creation, idle handling, and CPU context management for the Nios II port and binds architecture-specific conventions to generic kernel subsystems.

## Important APIs/Data Structures
- Primary callable routines include `arch_cpu_idle`, `machine_restart`, `machine_halt`, `machine_power_off`, `show_regs`, `flush_thread`.
- Exports architecture symbols including `pm_power_off`.
- The file is built around dependencies from `<linux/export.h>`, `<linux/sched.h>`, `<linux/sched/debug.h>`, `<linux/sched/task.h>`, `<linux/sched/task_stack.h>`, `<linux/mm_types.h>`.

## Control Flow
- The source is organized around `arch_cpu_idle`, `machine_restart`, `machine_halt`, `machine_power_off`, `show_regs`, `flush_thread`, which appear in the order callers or boot paths consume them.
- Control flow includes switch-based decoding of architecture causes, flags, or operation selectors.

## Dependencies
- Direct include dependencies are `<linux/export.h>`, `<linux/sched.h>`, `<linux/sched/debug.h>`, `<linux/sched/task.h>`, `<linux/sched/task_stack.h>`, `<linux/mm_types.h>`, `<linux/tick.h>`, `<linux/uaccess.h>`.

## Integration Points
- This file sits on the main Nios II control path and depends on the architecture headers under `sources/linux/arch/nios2/include/asm/` and `sources/linux/arch/nios2/include/uapi/asm/`.
- Its externally visible behavior is coupled to the MM, trap, and ABI support code elsewhere in `sources/linux/arch/nios2/mm/` and `sources/linux/arch/nios2/kernel/`.

## Risks
- This code sits on exception, syscall, or context-switch paths, so ABI drift or saved-register mistakes can break every user/kernel transition on the architecture.
- Because the file exports symbols to the rest of the architecture port, a local contract change can break distant callers without an obvious compile-time warning.

## Test/Build Signals
- Link-time visibility of routines like `arch_cpu_idle`, `machine_restart`, `machine_halt`, `machine_power_off`, `show_regs`, `flush_thread` is a direct build signal for this file.
- The strongest runtime signal is a clean boot plus stable exception, syscall, and signal behavior on the target architecture.
