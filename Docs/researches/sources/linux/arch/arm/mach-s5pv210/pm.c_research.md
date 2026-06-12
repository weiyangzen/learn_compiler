# Research: sources/linux/arch/arm/mach-s5pv210/pm.c

## Purpose
helper functions to save and restore register state.

## Important APIs/Data Structures
- functions: s3c_pm_do_save, s3c_pm_do_restore_core, s5pv210_read_eint_wakeup_mask, s5pv210_cpu_suspend, s5pv210_pm_prepare, s5pv210_suspend_enter, s5pv210_suspend_prepare, s5pv210_suspend_finish
- data structures: sleep_save, syscore
- static tables/arrays: s5pv210_core_save
- macros/constants: SAVE_ITEM

## Control Flow
The main callable path is organized around s3c_pm_do_save, s3c_pm_do_restore_core, s5pv210_read_eint_wakeup_mask, s5pv210_cpu_suspend, s5pv210_pm_prepare. The suspend path saves machine state, programs wake sources, hands control to `cpu_suspend()`, and restores register blocks and UART state on resume. Most state transitions are explicit MMIO read/modify/write sequences over controller registers rather than indirect helper APIs.

## Dependencies
- include dependencies: <linux/init.h>, <linux/suspend.h>, <linux/syscore_ops.h>, <linux/io.h>, <linux/soc/samsung/s3c-pm.h>, <asm/cacheflush.h>, <asm/suspend.h>, "common.h", "regs-clock.h"
- relies on Linux MMIO accessors and SoC virtual/physical address macros
- depends on Linux suspend, syscore, and CPU-resume infrastructure

## Integration Points
- installs platform suspend callbacks into the generic PM core
- integrates with syscore save/restore ordering for late suspend or early resume

## Risks
- This translation unit touches low-level board or SoC state, so wrong register values, GPIO polarity, or callback ordering can break boot, suspend, or peripheral bring-up in ways that are hard to recover from remotely.
- Register save/restore order matters; mismatched sequencing can leave clocks, wake masks, or interrupt controllers in a partially restored state.
- IRQ constants and wake-source masks are tightly coupled to silicon manuals; off-by-one mistakes tend to fail silently until real hardware interrupt traffic arrives.

## Test/Build Signals
- The clearest runtime signal is successful suspend/resume with wake events, UART recovery, and wake-status logging behaving as expected.
- Early failures usually show up as boot hangs, bad register reads, or peripheral probe errors because this code sits near MMIO setup.
