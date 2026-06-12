# Research: sources/linux/arch/powerpc/platforms/52xx/lite5200_sleep.S

## Purpose
This assembly file contains the Lite5200 low-power entry and resume code. It saves CPU/MMU state, copies a small suspend stub into SRAM, places SDRAM into self-refresh, powers the board down through a wakeup GPIO/QT chip path, and restores execution after boot firmware resumes control.

## Important APIs/Data Structures
The exported entry point is `lite5200_low_power`. The file also defines SRAM-resident suspend code, the `lite5200_wakeup` resume entry, a `registers` save area, and helper macros for saving/loading SPRs, BATs, and segment registers.

## Control Flow
`lite5200_low_power` saves execution context, flushes caches, copies `sram_code` into SRAM, disables caches, and branches there. The SRAM routine transitions SDRAM into self-refresh, disables SDRAM clocks, toggles GPIO wakeup/power signals, and spins until power is cut. Firmware later jumps into `lite5200_wakeup`, which restores MMU state, reenables translation and caches, restores special registers and scratch memory, and returns to the suspended kernel context.

## Dependencies
Depends on the C-side caller in `lite5200_pm.c`, fixed IMMR offsets, `CONFIG_KERNEL_START`, timebase calibration via `tb_ticks_per_usec`, and PowerPC SPR/MMU conventions.

## Integration Points
`lite5200_pm_enter()` is the direct caller. The code relies on firmware honoring the wakeup vector written near physical address 0 and on the saved-register layout matching C expectations.

## Risks
This path is extremely sensitive to platform firmware, BDI/debugger behavior, and exact register layout. Comments already call out heisenbug-like debugger interactions and resume fragility around SDRAM self-refresh and address translation.

## Test/Build Signals
Build signals are successful assembly of the exported low-power symbol and helper labels. Runtime signals are successful suspend/resume from `PM_SUSPEND_MEM`; failures would likely manifest as hangs before or after wake.
