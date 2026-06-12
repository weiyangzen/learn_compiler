# Research: sources/linux/drivers/clk/ux500/abx500-clk.c

## Purpose
This file registers AB8500/AB8505 PMIC clocks for the Ux500 platform and exposes them as a one-cell DT clock provider.

## Important APIs/Data Structures
- `ab8500_clks[]` and `ab8500_clk_data` hold the registered clock handles and exported provider data.
- `ab8500_reg_clks()` builds six clocks using `clk_reg_sysctrl_gate()`, `clk_reg_sysctrl_gate_fixed_rate()`, and `clk_reg_sysctrl_set_parent()`.
- `abx500_clk_probe()` selects the supported PMIC variant using `is_ab8500()` / `is_ab8505()`.
- `abx500_clk_driver` is registered at `arch_initcall()` time.

## Control Flow
- Probe fetches the parent AB8500 MFD state from `pdev->dev.parent`.
- `ab8500_reg_clks()` first enables SWAT via `ab8500_sysctrl_set()`, then registers buffered sysclk outputs, a fixed-rate `ulpclk`, an `intclk` parent selector, and `audioclk`.
- After registration it installs `of_clk_src_onecell_get` on the device tree node.

## Dependencies
- Depends on AB8500 sysctrl accessors, AB8500 MFD type helpers, DT clock bindings from `ste-ab8500.h`, and the local `clk.h` helper API.

## Integration Points
- Provides PMIC clock names such as `ab8500_sysclk2`, `ulpclk`, and `audioclk` to DT consumers.
- Reuses the `clk-sysctrl.c` helper layer instead of open-coding common clock framework ops.

## Risks
- The code does not unwind partially registered clocks if one registration in the middle fails.
- `of_clk_add_provider()` return status is ignored, so provider installation failures could be silent.
- Support is hard-coded to AB8500/AB8505 and rejects other ABX500 variants.

## Test/Build Signals
- Build-time signal is successful compilation against AB8500 headers and local helper APIs.
- Runtime signal is `registered clocks for ab850x` in probe plus successful DT clock lookups by consumers.
