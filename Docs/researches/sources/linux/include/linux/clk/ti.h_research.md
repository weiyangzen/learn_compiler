# Research: sources/linux/include/linux/clk/ti.h

## Purpose
This header declares TI OMAP/AM/DRA clock framework data structures and helper APIs for DPLL handling, idle control, low-level register access, device-tree clock initialization, and feature flags.

## Important APIs/Data Structures
Key structures are `clk_omap_reg`, `dpll_data`, `clk_hw_omap_ops`, `clk_hw_omap`, `ti_clk_ll_ops`, and `ti_clk_features`. Macros define enable flags, DPLL modes, and feature bits. APIs cover autoidle control, DPLL rate recalculation/reprogramming, low-level ops setup, provider initialization, SoC-specific DT init functions, and DPLL context save/restore.

## Control Flow
TI clock drivers initialize low-level register ops, register providers, set feature flags, then use `clk_hw_omap` and `dpll_data` with common clock callbacks. DPLL flows calculate rates, program multipliers/dividers, manage bypass/lock modes, and optionally save/restore context across low-power states.

## Dependencies
The header depends on common clock types, `regmap`, `device_node`, `__iomem`, `BIT`, error codes, and TI-specific config such as `CONFIG_ATAGS`.

## Integration Points
It integrates OMAP/TI SoC clock drivers with common clock providers, legacy ATAG initialization, DT-based initialization, clockdomains, and DPLL power-management code.

## Risks
DPLL data carries many register masks and mode fields; mismatches can misprogram clock rates. Autoidle and clockdomain flags affect power behavior. Legacy init stubs return `-ENXIO` when ATAG support is absent, so callers must handle failure.

## Test/Build Signals
Build signals include availability of SoC-specific init functions and ATAG stubs. Runtime signals include correct DPLL rates, successful context restore, stable standby detection, and expected clockdomain setup.
