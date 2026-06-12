# Research: sources/linux/arch/arm/mach-omap2/sleep34xx.S

## Purpose
This file contains the OMAP3 SRAM suspend/resume implementation, including CPU suspend entry, WFI sequencing, SDRC/DPLL bring-up, secure RAM save hooks, OMAP3630 L2 handling, full resume routines, and the ES3 SDRC DLL recovery helper.

## Important APIs/data structures
- Entry points: `enable_omap3630_toggle_l2_on_restore`, `save_secure_ram_context`, `omap34xx_cpu_suspend`, `omap3_do_wfi`, `omap3_do_wfi_sz`, `omap3_restore_es3`, `omap3_restore_3630`, `omap3_restore`, `es3_sdrc_fix`, and `es3_sdrc_fix_sz`.
- Embedded labels provide PRM/SDRC/control register addresses and parameter blocks such as `pm_prepwstst_core_p`, `scratchpad_base`, `control_mem_rta`, and `l2_inv_api_params`.

## Control flow
The suspend entry saves context conditionally depending on whether only WFI or full context loss is expected, then drops into the SRAM `omap3_do_wfi` path. The WFI code drains barriers, manages SDRC power and DLL state, waits for DPLL3 lock, and handles non-OFF modes separately. Resume paths restore context, optionally toggle L2 for OMAP3630, reestablish secure/L2 state, and branch back to the common CPU resume path. `es3_sdrc_fix` is a dedicated recovery routine for SDRC DLL lock issues on affected revisions.

## Dependencies
- Includes `omap34xx.h`, `iomap.h`, `cm3xxx.h`, `prm3xxx.h`, `sdrc.h`, `sram.h`, and `control.h`.
- Closely coupled to OMAP3 PRM/CM/SDRC register definitions and secure monitor behavior.

## Integration points
- `prm3xxx.c` configures many of the wakeup/reset conditions this assembly expects.
- SDRC setup from `sdrc.c` and timing support from `sdrc.h` are prerequisites for the SDRAM transitions.
- Higher-level PM code must copy and call these SRAM symbols appropriately.

## Risks
- This is one of the most hardware-sensitive files in the subset: it manages caches, SDRC DLL state, secure APIs, and silicon revision quirks.
- Small changes can break only certain revisions or only OFF-mode resume, which makes regressions difficult to detect without hardware coverage.

## Test/build signals
- Build signal is successful assembly of all SRAM entrypoints and size symbols.
- Runtime signal is robust OMAP3 suspend/resume, including ES3 DLL recovery and OMAP3630-specific L2 handling.
