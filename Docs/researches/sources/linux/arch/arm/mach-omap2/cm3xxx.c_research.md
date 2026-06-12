# Research: sources/linux/arch/arm/mach-omap2/cm3xxx.c

## Purpose
This file implements the OMAP3 CM backend. It provides OMAP3-specific clockdomain operations, `IDLEST` decoding, sleep dependency management, and a large suspend-resume CM context save or restore path.

## Important APIs/Data Structures
Exported interfaces include `omap3_clkdm_operations`, `omap3_cm_save_context()`, `omap3_cm_restore_context()`, `omap3_cm_save_scratchpad_contents()`, and `omap3xxx_cm_init()`. `struct omap3_cm_regs` is the central context snapshot structure storing dozens of CM register values needed across low-power transitions. `omap3xxx_cm_idlest_offs[]` maps `IDLEST` register IDs for old absolute register-address consumers.

## Control Flow
The file first implements `CLKSTCTRL` helpers and generic module-ready polling for OMAP3 semantics where the ready value differs from OMAP2. It then adds sleep dependency manipulation with `CM_SLEEPDEP`, plus allow-idle, deny-idle, wakeup, and sleep callbacks that coordinate with automatic dependencies. The `clk_enable` and `clk_disable` callbacks contain special handling for `CLKDM_MISSING_IDLE_REPORTING`. The context-save path reads a long list of CM registers into `cm_context`, and the restore path writes them back in a specific order, including an erratum-specific restoration of `AUTO_PERIPH_DPLL`. Initialization registers a `cm_ll_data` backend with the generic CM core.

## Dependencies
It depends on `prm2xxx_3xxx.h`, `cm.h`, `cm3xxx.h`, `cm-regbits-34xx.h`, and `clockdomain.h`, plus shared OMAP2/3 MMIO helpers through `cm2xxx_3xxx.h`.

## Integration Points
`cm_common.c` dispatches OMAP3 CM calls into this backend. OMAP3 suspend code depends on the save or restore helpers, and the clockdomain framework consumes `omap3_clkdm_operations`. `control.c` also interacts with the broader suspend story by saving complementary control-module state.

## Risks
This is one of the densest files in the subset. Risks include ordering mistakes in context restore, incorrect handling of errata like i671, and dependency mismatches when toggling `CLKTRCTRL` around autodependency updates. The `CLKDM_MISSING_IDLE_REPORTING` paths explicitly encode hardware quirks, so changes here can easily regress old OMAP3 silicon.

## Test/Build Signals
There are no local tests. Build signals are successful compilation and linkage of the large save or restore path. Runtime signals are correct OMAP3 suspend or resume behavior, preserved CM register state across low-power transitions, and stable clockdomain idle handling.
