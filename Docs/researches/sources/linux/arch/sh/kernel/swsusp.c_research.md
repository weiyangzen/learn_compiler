# Research: sources/linux/arch/sh/kernel/swsusp.c

## Purpose
Small SH software suspend helper layer for processor-state save and restore.

## Important APIs/Data Structures
- Key functions: `pfn_is_nosave()`, `save_processor_state()`, `restore_processor_state()`

## Control Flow
pfn_is_nosave() marks architecture-critical pages that must not be included in the suspend image, while save_processor_state() and restore_processor_state() preserve and restore CPU-local execution state around suspend-to-disk transitions.

## Dependencies
- Included headers indicate dependencies on `linux/mm.h`, `linux/sched.h`, `linux/suspend.h`, `asm/suspend.h`, `asm/sections.h`, `asm/tlbflush.h`, `asm/page.h`, `asm/fpu.h`.

## Integration Points
Hooks into the generic suspend/hibernate core through asm/suspend.h conventions and reuses TLB/FPU helpers needed to re-establish processor state.

## Risks
Hibernate state bugs may only appear on resume, long after the save operation completed. Missing a no-save range or forgetting a processor bit leads to resume corruption that is hard to localize.

## Test/Build Signals
- Build signal is straightforward linkage with suspend headers and low-level helpers. Runtime signal is successful suspend-to-disk and resume with intact CPU/MMU/FPU behavior.
