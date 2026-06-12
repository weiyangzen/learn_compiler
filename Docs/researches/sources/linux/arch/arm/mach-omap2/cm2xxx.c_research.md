# Research: sources/linux/arch/arm/mach-omap2/cm2xxx.c

## Purpose
This file implements the OMAP2xxx CM backend. It provides OMAP2-specific clockdomain operations, module-ready polling, DPLL autoidle helpers, and utility queries used by older OMAP2 power-management code.

## Important APIs/Data Structures
The main exported interfaces are `omap2xxx_cm_set_dpll_disable_autoidle()`, `omap2xxx_cm_set_dpll_auto_low_power_stop()`, `omap2xxx_cm_fclks_active()`, `omap2xxx_cm_mpu_retention_allowed()`, `omap2xxx_cm_get_core_clk_src()`, `omap2xxx_cm_get_core_pll_config()`, `omap2xxx_cm_set_mod_dividers()`, and `omap2xxx_cm_init()`. `omap2_clkdm_operations` is the backend `struct clkdm_ops` implementation exposed to the clockdomain layer. Internally, `omap2xxx_cm_idlest_offs[]` maps `IDLEST` register IDs to offsets.

## Control Flow
The file first provides helpers to read or write `CLKSTCTRL` policy and DPLL autoidle fields. It then implements `omap2xxx_cm_split_idlest_reg()` and `omap2xxx_cm_wait_module_ready()` so generic CM code can interpret old OMAP2 register layouts. Clockdomain callbacks toggle hardware-supervised idle or force wakeup or sleep depending on flags. The query helpers read CM registers to decide whether functional clocks are active or whether MPU retention is safe. `omap2xxx_cm_init()` finishes by registering a `cm_ll_data` backend with `cm_register()`, and the exit path unregisters it.

## Dependencies
It depends on `prm2xxx.h`, `cm.h`, `cm2xxx.h`, `cm-regbits-24xx.h`, and `clockdomain.h`, plus shared MMIO helpers from `cm2xxx_3xxx.h` through the header chain. It also uses generic wake dependency helpers such as `omap2_clkdm_add_wkdep()`.

## Integration Points
`cm_common.c` dispatches into this file through the registered `cm_ll_data`. The clockdomain framework consumes `omap2_clkdm_operations`, and OMAP2 PM code uses the exported utility functions to make retention and divider decisions.

## Risks
There are a few suspicious naming or semantic mismatches worth noting: `omap2xxx_cm_set_dpll_disable_autoidle()` writes the low-power-stop value while `omap2xxx_cm_set_dpll_auto_low_power_stop()` writes the disable value, so callers must trust the implementation rather than the names. The retention policy helper hardcodes a list of clocks whose activity blocks MPU retention, which is fragile if the hardware model changes. As with all old OMAP2 code, register-layout assumptions are embedded rather than discovered.

## Test/Build Signals
There are no unit tests here. Build signals are successful linkage of `omap2_clkdm_operations` and `omap2xxx_cm_init()`. Runtime signals are correct module-ready polling, sane retention decisions, and stable OMAP2 suspend or idle behavior.
