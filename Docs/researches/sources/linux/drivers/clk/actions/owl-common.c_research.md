# Research: sources/linux/drivers/clk/actions/owl-common.c

## Purpose
Implements the shared platform/regmap/bootstrap logic for Actions Owl clock drivers. It centralizes MMIO-to-regmap setup, pushes the regmap pointer into every described clock, and registers all `clk_hw` instances with the common clock framework.

## Important APIs/Data Structures
- `owl_regmap_config`: 32-bit register/stride/value configuration with `.max_register = 0x00cc`.
- `owl_clk_set_regmap(const struct owl_clk_desc *desc, struct regmap *regmap)`.
- `owl_clk_regmap_init(struct platform_device *pdev, struct owl_clk_desc *desc)`.
- `owl_clk_probe(struct device *dev, struct clk_hw_onecell_data *hw_clks)`.

## Control Flow
`owl_clk_regmap_init()` ioremaps resource 0, creates a MMIO regmap, then calls `owl_clk_set_regmap()` to populate `common->regmap` in every entry of `desc->clks` and stores the regmap on `desc`. `owl_clk_probe()` iterates through the onecell `hws[]`, skips `NULL` or error entries, registers each clock with `devm_clk_hw_register()`, and finally installs the OF clock provider via `devm_of_clk_add_hw_provider()`.

## Dependencies
- Linux platform device resource mapping via `devm_platform_ioremap_resource`.
- Regmap MMIO infrastructure via `devm_regmap_init_mmio`.
- Common clock framework registration APIs.
- Shared descriptor types from `owl-common.h`.

## Integration Points
- Called by `s500_clk_probe()`, `s700_clk_probe()`, and `s900_clk_probe()`.
- Provides the regmap that helper clocks in `owl-gate`, `owl-mux`, `owl-divider`, `owl-factor`, and `owl-pll` read from and write to.
- The `clk_hw_onecell_data` passed in is assembled by SoC files and becomes the device tree clock provider.

## Risks
- `owl_clk_regmap_init()` logs regmap failures with `pr_err`, but its callers in the SoC files do not check the return value before continuing, so probe can proceed with an invalid `desc->regmap`.
- The hardcoded `max_register` assumes CMU register space shape; a newer SoC exceeding `0x00cc` would silently fall outside the regmap window.
- `owl_clk_set_regmap()` trusts `desc->clks`/`num_clks` consistency and has no bounds or sanity checking.

## Test/Build Signals
- Compile coverage ensures the descriptor and helper APIs line up with the SoC files.
- Runtime signals are probe success, per-clock registration errors from `devm_clk_hw_register()`, and provider-add errors from `devm_of_clk_add_hw_provider()`.
- A failing regmap init emits `failed to init regmap`.
