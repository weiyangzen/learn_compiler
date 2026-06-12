# Research: sources/linux/arch/um/kernel/reboot.c

## Purpose
- Maps generic reboot and poweroff requests onto UML shutdown cleanup and SKAS host-process teardown.

## Important APIs/Data Structures
- Exported symbols/hooks: `EXPORT_SYMBOL(pm_power_off);`.

## Control Flow
- `uml_cleanup()` disables normal kmalloc-dependent exit paths, runs UML exitcall hooks, then iterates the task list to kill traced host processes by mm context pid.
- `machine_restart()`, `machine_power_off()`, and `machine_halt()` are thin wrappers that pick the SKAS reboot or halt backend after common cleanup.

## Dependencies
- Direct includes reference: `<linux/sched/signal.h>`, `<linux/sched/task.h>`, `<linux/sched/mm.h>`, `<linux/spinlock.h>`, `<linux/slab.h>`, `<linux/oom.h>`, `<linux/reboot.h>`, `<kern_util.h>`, ....
- This file sits on the kernel-facing side of UML and depends on Linux core subsystems plus the host adapter APIs exposed through `os.h`/SKAS helpers.

## Integration Points
- The file is a glue layer in UML, so its value is mostly at subsystem boundaries rather than as a standalone algorithm.

## Risks
- The code is infrastructure-heavy and sits on subsystem boundaries, so failures often surface as indirect boot, build, or teardown problems.

## Test/Build Signals
- The file is 76 lines long, so build coverage should at least compile this translation unit in a UML-enabled configuration.
- Shutdown validation is behavioral: reboot, halt, and poweroff should reap traced helper processes instead of leaving zombies behind.
