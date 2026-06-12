# Research: sources/linux/arch/s390/kernel/ctlreg.c

## Purpose
This file centralizes system-wide control-register updates on s390 and keeps the architectural save image in absolute lowcore synchronized with the live CPU register state.

## Important APIs/data structures
Important exported APIs are `system_ctlreg_lock()`, `system_ctlreg_unlock()`, `system_ctlreg_init_save_area(struct lowcore *lc)`, and `system_ctlreg_modify(unsigned int cr, unsigned long data, int request)`. Internal coordination uses `system_ctl_lock`, `system_ctlreg_area_init`, and `struct ctlreg_parms`.

## Control flow
`system_ctlreg_init_save_area()` snapshots control registers 0-15 into both the current CPU lowcore and absolute lowcore, then marks the save area initialized. `system_ctlreg_modify()` converts a high-level request (`CTLREG_SET_BIT`, `CTLREG_CLEAR_BIT`, or `CTLREG_LOAD`) into `ctlreg_parms`. If the save area is initialized, it serializes access, updates the absolute-lowcore saved copy, and calls `system_ctlreg_update()`. That helper either updates the local CPU directly during early boot or uses `on_each_cpu()` to run `ctlreg_callback()` everywhere, which loads the new register values into live hardware state.

## Dependencies
It depends on SMP helpers, spinlocks, interrupt control, `asm/ctlreg.h`, `asm/abs_lowcore.h`, and the low-level `__local_ctl_store/__local_ctl_load` primitives.

## Integration points
This file is the backend for arch code that needs to toggle low-address protection, addressing-mode controls, and other system control-register bits consistently across CPUs while preserving restart/save-area state.

## Risks
Incorrect synchronization here can desynchronize saved control-register images from live CPU state. The early-boot path is also special-cased to avoid `on_each_cpu()` too early, so callers rely on boot-state handling being correct.

## Test/build signals
There are no local tests. Runtime confidence comes from successful boot-time and SMP-wide control-register updates, especially in code that toggles protection or addressing features.
