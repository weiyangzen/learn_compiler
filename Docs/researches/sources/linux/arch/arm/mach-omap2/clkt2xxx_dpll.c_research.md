# Research: sources/linux/arch/arm/mach-omap2/clkt2xxx_dpll.c

## Purpose
Implements OMAP2xxx-specific DPLL idle-control hooks for the TI clock framework.

## Important APIs/data structures
- `_allow_idle()` and `_deny_idle()`: internal helpers that toggle DPLL autoidle behavior.
- `clkhwops_omap2xxx_dpll`: exported `struct clk_hw_omap_ops` with `.allow_idle` and `.deny_idle`.

## Control flow
The helper functions validate that the clock and its `dpll_data` are present, then call `omap2xxx_cm_set_dpll_auto_low_power_stop()` or `omap2xxx_cm_set_dpll_disable_autoidle()`. The file exposes these hooks as an ops table for use by clock registration code.

## Dependencies
Depends on the generic OMAP clock framework, `cm2xxx` PRCM accessors, and the DPLL metadata embedded in `struct clk_hw_omap`.

## Integration points
Supplies SoC-specific behavior plugged into clock objects that represent OMAP2xxx DPLLs. Other clock code uses the ops table rather than touching PRCM autoidle bits directly.

## Risks
The implementation is intentionally narrow and assumes a single DPLL autoidle control model. It does not distinguish alternate low-power bypass modes noted in comments, so power behavior is somewhat simplified.

## Test/build signals
Build linkage of `clkhwops_omap2xxx_dpll` into the clock tree is the primary signal. Runtime validation is indirect through correct DPLL idle behavior and low-power transitions.
