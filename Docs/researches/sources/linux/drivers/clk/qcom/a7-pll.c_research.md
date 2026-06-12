# Research: sources/linux/drivers/clk/qcom/a7-pll.c

## Purpose
This driver registers the A7 PLL used on SDX55-class systems. It is a compact PLL provider that configures a Lucid alpha PLL once, registers it, and exposes it through the OF clock provider interface.

## Important APIs/Data Structures
- `lucid_vco[]` describes the PLL VCO operating range.
- `a7pll` is a statically defined `struct clk_alpha_pll` with `CLK_ALPHA_PLL_TYPE_LUCID` register layout and `bi_tcxo` as its parent.
- `a7pll_config` holds the fixed alpha PLL programming values.
- `a7pll_regmap_config` describes the 32-bit register map.
- `qcom_a7pll_probe()` performs MMIO mapping, conditional configuration, clock registration, and OF provider export.

## Control Flow
Probe maps the first platform resource and wraps it in a regmap. It then reads `LUCID_PLL_OFF_L_VAL` at the PLL offset. If the `l` value is zero, the driver assumes the PLL has not been configured yet and calls `clk_lucid_pll_configure(&a7pll, regmap, &a7pll_config)`. After that it registers the regmap-backed clock and publishes it via `devm_of_clk_add_hw_provider()`. There is no per-instance dynamic allocation; the static `a7pll` definition is reused for matching nodes.

## Dependencies
- Linux regmap and common clock frameworks.
- Qualcomm alpha PLL helper code from `clk-alpha-pll.h`.
- A DT parent clock named `bi_tcxo`.
- OF compatible `qcom,sdx55-a7pll`.

## Integration Points
- Serves as the PLL parent that the SDX55 APCS mux/divider driver later treats as `"pll"`.
- Depends on board DT to provide the MMIO region and parent reference.
- Because the clock name is fixed to `a7pll`, downstream consumers expect a single logical provider per SoC instance.

## Risks
- The driver only checks whether `l_val` is zero before deciding to program the PLL; partial or stale firmware configuration would not be corrected.
- The static `a7pll` object makes the code simple, but it also assumes one compatible instance rather than many independent blocks.
- There is no explicit error reporting around the `regmap_read()` used for the configuration gate.

## Test/Build Signals
- Built by `CONFIG_QCOM_A7PLL`.
- Uses `module_platform_driver()`, so the basic build/probe signal is whether the compatible node can bind and export a provider.
- No unit tests or debugfs hooks are defined in the file.
