# Research: sources/linux/arch/arm/mach-omap1/pm.c

## Purpose
Implements OMAP1 power-management runtime idle and deep-suspend behavior. It coordinates register save/restore, wakeup mask programming, SRAM-resident suspend code invocation, debugfs/sysfs observability, and suspend-specific serial wake routing.

## Important APIs/data structures
- `omap1_pm_idle()`: idle path that either executes a lightweight `wait for interrupt` sequence or jumps into SRAM suspend code when dynamic sleep is allowed.
- `omap1_pm_suspend()`: full deep-sleep entry/exit sequence.
- `omap_pm_wakeup_setup()`: board-oriented helper that masks/unmasks wake-capable interrupts in IH1/IH2.
- `sleep_while_idle_attr`: sysfs attribute controlling `enable_dyn_sleep`.
- Save arrays such as `arm_sleep_save[]`, `dsp_sleep_save[]`, `ulpd_sleep_save[]`, `mpui1510_sleep_save[]`, `mpui1610_sleep_save[]`: per-block scratch state indexed by enums from `pm.h`.
- `omap_sram_suspend`: function pointer to SRAM-copied low-level suspend code.

## Control flow
Boot/runtime flow is split between idle and suspend. `omap1_pm_idle()` disables FIQ, derives an `ARM_IDLECT1` mask based on timer, DMA, and SoC conditions, and either performs an inline idle instruction with temporary register programming or calls the SRAM suspend routine with the current IDLECT values. `omap1_pm_suspend()` logs entry, enables serial wake rerouting, disables interrupts, saves MPUI/ARM/ULPD/DSP context conditionally by CPU type, stops DSP clocks, programs wakeup IRQ masks, disables the watchdog, and jumps into SRAM suspend code. On resume it restores DSP clocks, ARM/ULPD/MPUI state, clears ULPD soft disable on non-15xx parts, reenables interrupts, restores serial routing, and logs wakeup.

## Dependencies
Depends on OMAP1 register access helpers from `omap1-io`, SoC detection macros from local headers, DMA state via `omap_dma_running()`, timer-specific mask adjustment via `omap_dm_timer_modify_idlect_mask()`, serial wake support from `pm.h`/`serial.c`, SRAM support from `sram.h`, and low-level suspend symbols provided by assembly/SRAM setup files.

## Integration points
Exports `omap1_pm_idle()` and `omap1_pm_suspend()` for machine PM integration. Uses sysfs/debugfs to expose policy and register state. Integrates with interrupt controller registers, watchdog registers, DSP/ULPD blocks, and SRAM-resident assembly suspend routines. The file's behavior is tightly coupled to `pm.h`, `sleep.S`, and SRAM initialization.

## Risks
The logic is heavily SoC- and errata-specific, with many direct register writes and only partial abstraction. Wakeup configuration is explicitly described as board-specific, so reuse across boards is fragile. Incorrect timer/DMA assumptions can cause missed wakeups or invalid sleep entry. Resume correctness depends on exact save/restore ordering and on SRAM code being copied and callable.

## Test/build signals
Build signals include conditional compilation for `CONFIG_OMAP_MPU_TIMER`, `CONFIG_OMAP_DM_TIMER`, `CONFIG_DEBUG_FS`, and `CONFIG_OMAP_SERIAL_WAKE`. Runtime signals are the suspend/resume `printk()` messages, sysfs validation errors for `sleep_while_idle`, and debugfs register dumps when enabled. No dedicated self-test appears in the file.
