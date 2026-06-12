# Research: sources/linux/arch/arm/mach-omap2/clkt2xxx_dpllcore.c

## Purpose
Implements OMAP2xxx DPLL/core-clock composite rate calculation and reprogramming, including SDRC coordination and SRAM-assisted PRCM updates.

## Important APIs/data structures
- `dpll_core_ck`: cached `struct clk_hw_omap *` for the combined DPLL/core clock.
- `omap2xxx_clk_get_core_rate()`: derives current core clock rate from DPLL output and core clock source multiplier.
- `omap2_dpllcore_round_rate()`: rounds requested rates against the active PRCM rate set.
- `omap2_dpllcore_recalc()` and `omap2_reprogram_dpllcore()`: clock framework hooks.
- `omap2xxx_clkt_dpllcore_init()`: stores the cached DPLL/core clock pointer.

## Control flow
The core-rate getter reads DPLL rate then scales or replaces it based on `CORE_CLK_SRC`. Reprogramming first handles simple x1/x2 source switches via SDRC reprogramming, then for true rate changes validates the target against the active PRCM set, constructs temporary PLL register values from `dpll_data`, prepares SDRC bypass parameters, optionally enters bypass mode, updates PRCM through `omap2_set_prcm()`, reinitializes SDRC DLL parameters, and restores the final core source.

## Dependencies
Depends on OMAP clock core types, OMAP2xxx PRCM accessors, SDRC helpers, PRCM rate-table globals from `clkt2xxx_virt_prcm_set.c`, and SRAM-based clock-reprogramming support indirectly through `omap2_set_prcm()`.

## Integration points
Serves as the clock-framework implementation for the OMAP2xxx composite DPLL/core clock and is tightly coupled with DVFS/rate-table logic in `clkt2xxx_virt_prcm_set.c`.

## Risks
This code directly manipulates low-level PLL and SDRAM timing relationships. It assumes the current PRCM rate table accurately represents valid transitions and that SDRC sequencing is correct. Errors here can destabilize both CPU clocks and memory timing.

## Test/build signals
Build signals include successful linkage against SDRC/PRCM helpers. Runtime validation is the ability to change core rates without hangs, memory corruption, or invalid rate reporting. Invalid requests explicitly return `-EINVAL`.
