# Research: sources/linux/arch/um/kernel/skas/process.c

## Purpose
- Starts the UML kernel process and exposes SKAS helpers for the current task's stub stack and mm context.

## Important APIs/Data Structures
- The file is mostly structural; its main data is section layout or object-list metadata rather than callable APIs.

## Control Flow
- `start_uml()` spawns `start_kernel_proc()` and never returns to a normal caller; the child path enters `start_kernel()` directly.
- The remaining helpers mostly expose current-thread SKAS state such as stub stack pointer and mm turnstile synchronization.

## Dependencies
- Direct includes reference: `<linux/init.h>`, `<linux/sched/mm.h>`, `<linux/sched/task_stack.h>`, `<linux/sched/task.h>`, `<linux/smp-internal.h>`, `<asm/tlbflush.h>`, `<as-layout.h>`, `<kern.h>`, ....
- This file sits on the kernel-facing side of UML and depends on Linux core subsystems plus the host adapter APIs exposed through `os.h`/SKAS helpers.

## Integration Points
- Integrates with the SKAS userspace-helper path, where kernel-side UML code mirrors state into traced host processes.

## Risks
- The code is infrastructure-heavy and sits on subsystem boundaries, so failures often surface as indirect boot, build, or teardown problems.

## Test/Build Signals
- The file is 79 lines long, so build coverage should at least compile this translation unit in a UML-enabled configuration.
