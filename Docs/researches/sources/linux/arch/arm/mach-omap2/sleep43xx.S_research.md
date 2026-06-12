# Research: sources/linux/arch/arm/mach-omap2/sleep43xx.S

## Purpose
This assembly file implements AM43xx SRAM suspend/resume helpers for deep sleep, combining AM33xx-style EMIF handling with AM43xx-specific PRM/CM layout, RTC-coordinated power loss timing, and L2 cache restore steps.

## Important APIs/data structures
- Entry points: `am43xx_do_wfi`, `am43xx_resume_offset`, `am43xx_resume_from_deep_sleep`, `am43xx_emif_sram_table`, `am43xx_pm_sram`, `am43xx_pm_ro_sram_data`, and `am43xx_do_wfi_sz`.
- Data labels include `am43xx_phys_emif_poweroff`, virtual/physical MPU and EMIF clock-control addresses, L2 SMC parameter labels, and DDR helper tables.

## Control flow
`am43xx_do_wfi` stores PM flags, captures the L2 base before EMIF shutdown, optionally flushes caches, refreshes RTC virtual addresses when needed, optionally enters DDR self-refresh, saves EMIF context if PER loses state, disables EMIF, optionally waits two seconds for RTC power-off mode, coordinates with the wakeup M3 path, and executes WFI. Abort handling restores MPU clocking, re-enables EMIF, exits self-refresh, and reports the abort. `am43xx_resume_from_deep_sleep` restores MPU clock policy, re-enables EMIF, restores L2 auxiliary control, invalidates L2 through secure calls, and resumes common CPU code.

## Dependencies
- Includes TI EMIF SRAM and PM33xx platform headers, assembler/page/L2 headers, `cm33xx.h`, `common.h`, `iomap.h`, `omap-secure.h`, `omap44xx.h`, `pm-asm-offsets.h`, `prm33xx.h`, and `prcm43xx.h`.

## Integration points
- `prcm43xx.h` supplies the AM43xx-specific PRM/CM offsets used in the low-level sequence.
- `prm44xx.c` provides the AM43xx PRM backend and context-save support that complement this SRAM routine.
- Higher-level PM code must stage the SRAM data and invoke these entrypoints.

## Risks
- The sequence spans RTC power-loss timing, EMIF poweroff, secure L2 operations, and abort recovery, so ordering bugs are high impact.
- AM43xx-specific adaptations sit on top of code patterns shared with AM33xx, increasing the risk of family-crossing mistakes.

## Test/build signals
- Build signal is successful assembly of SRAM suspend/resume entrypoints.
- Runtime signal is correct AM43xx deep sleep, EMIF restore, RTC-assisted suspend, and L2 recovery.
