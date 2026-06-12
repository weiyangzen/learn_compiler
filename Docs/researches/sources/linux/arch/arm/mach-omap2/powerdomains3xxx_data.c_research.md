# Research: sources/linux/arch/arm/mach-omap2/powerdomains3xxx_data.c

## Purpose
Defines OMAP3, AM35x, and TI81xx powerdomain inventories and, for TI81xx, a small custom `pwrdm_ops` backend needed for variant-specific PRM register behavior.

## Important APIs/Data Structures
- Large sets of `struct powerdomain` objects cover OMAP3430 variants, AM35x, TI814x, and TI816x.
- Registration arrays partition domains by silicon revision: `powerdomains_omap3430_common[]`, `powerdomains_omap3430es1[]`, `powerdomains_omap3430es2_es3_0[]`, `powerdomains_omap3430es3_1plus[]`, `powerdomains_am35x[]`, `powerdomains_ti814x[]`, and `powerdomains_ti816x[]`.
- TI81xx custom backend pieces: `ti81xx_pwrdm_set_next_pwrst()`, `ti81xx_pwrdm_read_next_pwrst()`, `ti81xx_pwrdm_read_pwrst()`, `ti81xx_pwrdm_read_logic_pwrst()`, `ti81xx_pwrdm_wait_transition()`, and `ti81xx_pwrdm_operations`.
- Entry point: `omap3xxx_powerdomains_init()`.

## Control Flow
- `omap3xxx_powerdomains_init()` first filters for OMAP34xx or TI81xx.
- Non-TI81xx systems register the standard `omap3_pwrdm_operations`; TI81xx systems replace that with `ti81xx_pwrdm_operations`.
- The function selects the appropriate registration arrays based on silicon revision and then calls `pwrdm_complete_init()`.

## Dependencies
- Depends on SoC revision detection, generic powerdomain APIs, and OMAP/TI81xx PRCM register definitions.
- Reuses shared OMAP2/3 powerdomains from `powerdomains2xxx_3xxx_data.c`.

## Integration Points
- Populates the powerdomain registry used by `pm34xx.c` on OMAP3 and by TI81xx PM flows.
- Connects TI81xx domain descriptions with the TI81xx-specific low-level register backend.

## Risks
- Revision-based selection is complex and tightly bound to errata and hardware generation, so incorrect gating can register the wrong domain set.
- TI81xx custom read paths special-case GFX register offsets, which is fragile but necessary.
- Many domains differ only subtly across revisions; maintenance errors are easy in this table-heavy file.

## Test/Build Signals
- Build signal is successful compilation for OMAP3/TI81xx targets.
- Runtime signals are correct domain registration per revision, stable transitions, and absence of TI81xx transition timeout logs.
