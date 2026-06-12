# Research: sources/linux/arch/arc/kernel/asm-offsets.c

## Purpose
Generates assembler-visible offsets and structure sizes for ARC task, thread, MM, and register layouts.

## Important APIs/Data Structures
- The file is mostly build or ABI metadata rather than a function-heavy implementation unit.

## Control Flow
The `main()` function emits `DEFINE()` and `OFFSET()` records consumed by Kbuild, keeping assembly macros aligned with C structure layouts.

## Dependencies
- Includes: <linux/sched.h>, <linux/mm.h>, <linux/interrupt.h>, <linux/thread_info.h>, <linux/kbuild.h>, <linux/ptrace.h>, <asm/hardirq.h>, <asm/page.h>

## Integration Points
Feeds `asm-offsets.h`, which in turn is included by entry, boot, and context-switch assembly.

## Risks
Any missing or stale offset breaks low-level assembly immediately. This file is part of the synchronization mechanism between C and assembly, not optional documentation.

## Test/Build Signals
Pure build-time signal: a successful offsets generation pass is required before ARC assembly can compile correctly.
