# Research: sources/linux/drivers/clk/qcom/hfpll.c

## Purpose
Registers a single Qualcomm HFPLL clock instance from device tree. The same driver supports several SoC-specific HFPLL register layouts and rate limits through `hfpll_data` tables.

## Important APIs/data structures
- `struct hfpll_data` instances (`qcs404`, `msm8976_a53`, `msm8976_a72`, `msm8976_cci`) parameterize register offsets, configuration values, default `l_val`, VCO behavior, and allowed rate ranges.
- `qcom_hfpll_match_table[]` selects the correct `hfpll_data` based on compatible string.
- `struct clk_hfpll` from `clk-hfpll.h` is the concrete clock object registered with `devm_clk_register_regmap()`.
- `hfpll_regmap_config` defines the fixed MMIO layout used by all variants.

## Control flow
`qcom_hfpll_probe()` allocates a `clk_hfpll`, maps the MMIO resource, creates a regmap, reads the output clock name from `clock-output-names`, selects the SoC-specific `hfpll_data` from the OF match table, and registers the clock using `clk_ops_hfpll`. It then exposes the clock with `devm_of_clk_add_hw_provider()`.

## Dependencies
- Linux common clock framework plus Qualcomm HFPLL-specific ops from `clk-hfpll.h`.
- A DT node that provides `clock-output-names` and one parent clock at index 0.
- Regmap-backed MMIO access.

## Integration points
- Exposes exactly one hardware clock provider per platform device.
- Consumes a single unnamed parent via `clk_parent_data { .index = 0 }`.
- Uses `CLK_IGNORE_UNUSED` so the framework will not gate the clock even if it appears unused, preserving firmware responsibility.

## Risks
- The driver refuses to probe without `clock-output-names`, so DT omissions are fatal.
- Correct behavior depends on the `hfpll_data` table matching the actual hardware variant; the same source supports multiple incompatible PLL setups.
- The choice to ignore unused clocks avoids accidental shutdowns but can mask integration problems where Linux never properly manages the clock.

## Test/build signals
- Build signals are successful linkage against `clk_ops_hfpll` and the OF match table.
- Runtime success requires MMIO mapping, regmap creation, clock registration, and OF provider registration to complete.
- No local test harness exists; validation is typically consumer ability to acquire the named HFPLL output.
