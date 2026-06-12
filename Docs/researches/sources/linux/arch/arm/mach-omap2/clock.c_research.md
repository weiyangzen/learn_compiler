# Research: sources/linux/arch/arm/mach-omap2/clock.c

## Purpose
Provides mach-omap2-specific low-level clock operations wiring and initializes SoC-dependent clock feature flags for the TI common clock code.

## Important APIs/data structures
- `omap_clk_ll_ops`: `struct ti_clk_ll_ops` populated with clockdomain callbacks and CM helpers.
- `omap2_clk_setup_ll_ops()`: registers the low-level ops with the TI clock layer.
- `ti_clk_init_features()`: computes `struct ti_clk_features` based on SoC revision/class.
- DPLL Fint-range constants and bypass-bit selections for OMAP2/3/4/AM33xx/AM43xx/OMAP5/DRA7.

## Control flow
Early clock init calls `omap2_clk_setup_ll_ops()` to hand clockdomain and CM callbacks to the generic TI clock layer. `ti_clk_init_features()` then inspects CPU/SoC family and revision to fill feature fields such as DPLL Fint limits, supported bypass mode bits, jitter-correction capability, GP-device flag, CM idle-status polarity, and errata flags before calling `ti_clk_setup_features()`.

## Dependencies
Depends on the generic TI clock framework, local clockdomain and CM helpers, CPU/SoC detection, and trace/power infrastructure.

## Integration points
This file is the bridge between mach-omap2 hardware knowledge and the reusable TI clock framework. Other clock sources in the subset rely on these low-level ops and feature flags being registered correctly.

## Risks
Feature selection is broad and family-dependent; a wrong CPU/revision check can misconfigure DPLL handling across the entire clock tree. The code centralizes several errata and polarity quirks, so regressions have wide blast radius.

## Test/build signals
Build success requires the TI clock framework symbols. Runtime evidence includes successful early clock initialization and correct DPLL/CM behavior for the detected SoC family. There are no explicit logs in the normal path.
