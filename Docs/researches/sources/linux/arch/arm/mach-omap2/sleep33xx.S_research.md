# Research: sources/linux/arch/arm/mach-omap2/sleep33xx.S

## Purpose
This assembly file implements AM33xx SRAM-resident suspend and resume helpers for WFI, DDR self-refresh, EMIF disable/enable, cache maintenance, and deep-sleep resume.

## Important APIs/data structures
- Entry points: `am33xx_do_wfi`, `am33xx_resume_offset`, `am33xx_resume_from_deep_sleep`, `am33xx_pm_sram`, `am33xx_pm_ro_sram_data`, and `am33xx_do_wfi_sz`.
- Embedded data labels such as `kernel_flush`, `virt_mpu_clkctrl`, `virt_emif_clkctrl`, `phys_emif_clkctrl`, and `am33xx_emif_sram_table`.
- Uses PM flags supplied through `linux/platform_data/pm33xx.h` and EMIF SRAM helper interfaces.

## Control flow
`am33xx_do_wfi` saves flags into SRAM data space, conditionally flushes caches if MPU context will be lost, optionally enters DDR self-refresh, saves EMIF context if PER context may be lost, disables EMIF, coordinates with the wakeup M3 path if present, and executes WFI. If a late interrupt aborts suspend, the routine restores MPU clocking, re-enables EMIF, exits self-refresh if needed, restores caches, and reports the abort. Deep-sleep resume re-enables EMIF and branches back to the common CPU resume routine.

## Dependencies
- Includes linkage/assembler/page headers, `linux/platform_data/pm33xx.h`, `linux/ti-emif-sram.h`, `iomap.h`, `cm33xx.h`, and `pm-asm-offsets.h`.

## Integration points
- Higher-level AM33xx PM code must populate the SRAM data section and call these symbols from SRAM.
- EMIF SRAM routines and PM flag definitions coordinate the DDR/self-refresh portions.

## Risks
- The code interleaves cache management, EMIF gating, and MPU clock control, so sequencing mistakes can destroy resume reliability.
- Abort handling is explicit and must preserve enough state to back out safely after a late interrupt.

## Test/build signals
- Build signal is successful assembly export of the suspend/resume symbols and size marker.
- Runtime signal is reliable AM33xx suspend, abort recovery, and deep-sleep resume with DDR preserved.
