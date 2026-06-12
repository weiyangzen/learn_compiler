# Research: sources/linux/arch/arm/mach-omap2/clock.h

## Purpose
Declares mach-omap2 clock constants and the small public interface used by OMAP2+ clock helpers.

## Important APIs/data structures
- Rate-availability flags such as `RATE_IN_242X`, `RATE_IN_34XX`, `RATE_IN_AM33XX`, and grouped aliases.
- Core clock source constants `CORE_CLK_SRC_32K`, `CORE_CLK_SRC_DPLL`, `CORE_CLK_SRC_DPLL_X2`.
- DPLL mode constants for OMAP2xxx/3xxx/4xxx bypass and locked states.
- `omap_clk_ll_ops` declaration and init prototypes `omap2_clk_setup_ll_ops()` / `ti_clk_init_features()`.

## Control flow
No runtime control flow. The header defines the symbolic constants used by clock and DVFS code to interpret rate tables and PRCM fields.

## Dependencies
Includes TI clock framework headers and generic kernel headers. It is shared across multiple mach-omap2 clock sources.

## Integration points
Used by `clock.c`, `clkt2xxx_dpllcore.c`, `clkt2xxx_virt_prcm_set.c`, and `clockdomain.h` to keep PRCM field interpretation consistent.

## Risks
The header encodes SoC-family-specific bit values in one place. Errors here would silently skew rate calculations or DPLL mode interpretation across multiple source files.

## Test/build signals
Compilation of dependent clock files is the main signal. Runtime confidence comes from correct rate calculations and DPLL state handling in those consumers.
