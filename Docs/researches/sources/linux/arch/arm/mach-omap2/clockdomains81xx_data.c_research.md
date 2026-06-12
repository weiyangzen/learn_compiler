# Research: sources/linux/arch/arm/mach-omap2/clockdomains81xx_data.c

## Purpose
This file provides TI81xx clockdomain descriptions for TI814x and TI816x variants. It is a data-driven bridge between TI81xx PRCM register offsets and the generic OMAP clockdomain framework.

## Important APIs/Data Structures
The core structures are `struct clockdomain` objects such as `alwon_l3_fast_81xx_clkdm`, `active_gem_816x_clkdm`, and `default_pci_816x_clkdm`. Each entry records a clockdomain name, owning powerdomain name, CM module offset, clockdomain register offset, and capability flags such as `CLKDM_CAN_SWSUP` or `CLKDM_CAN_HWSUP_SWSUP`. `clockdomains_ti814x[]` and `clockdomains_ti816x[]` are the per-SoC registration tables. The exported init hooks are `ti814x_clockdomains_init()` and `ti816x_clockdomains_init()`.

## Control Flow
The file is initialization-only. It declares common TI81xx clockdomains, adds TI816x-specific entries, then chooses the appropriate table in the SoC-specific init function. Each init function registers `am33xx_clkdm_operations`, registers the table with the clockdomain framework, and calls `clkdm_complete_init()`.

## Dependencies
It depends on `clockdomain.h` for framework types and `cm81xx.h` for CM module and clockdomain offsets. The operational behavior comes from `am33xx_clkdm_operations` in `cm33xx.c`, so TI81xx reuses the AM33xx-style clockdomain transition helpers.

## Integration Points
Board and SoC init code for TI814x or TI816x must call the matching init function. The `.name` fields are framework-visible identifiers looked up by other power-management code. The file also documents a hardware-supervision quirk in comments, so its flags encode a hardware policy decision that other files assume is already handled here.

## Risks
The main risk is mismodeling which domains support hardware supervision. The comment already notes ambiguity between TI trees and the TRM; choosing the wrong capability affects idle transitions. Because several offsets reuse the same CM module but map different powerdomains, a mismatched `.pwrdm` name or offset can create hard-to-debug suspend or wake failures.

## Test/Build Signals
Build signals are successful inclusion of `cm81xx.h` constants and linkage against `am33xx_clkdm_operations`. Runtime signals are correct registration of TI814x/TI816x clockdomains and expected idle behavior on those SoCs. There are no file-local tests.
