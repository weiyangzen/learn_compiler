# Research: sources/linux/drivers/clk/meson/a1-pll.c

## Purpose
This file declares the Amlogic A1 PLL controller: the fixed PLL DCO/output pair, the configurable HiFi PLL, and the derived `fclk_div{2,3,5,7}` outputs exported to the rest of the SoC.

## Important APIs/data structures
- `struct clk_regmap` entries describe both raw PLLs (`struct meson_clk_pll_data`) and simple gate outputs (`struct clk_regmap_gate_data`).
- `a1_hifi_pll_range` and `a1_hifi_pll_init_regs[]` capture the allowed multiplier range and mandatory initialization register sequence for the HiFi PLL.
- Fixed-factor clocks model the divide stages feeding the gated `fclk_div*` outputs.
- `a1_pll_hw_clks[]` is the indexed export table, wrapped by `a1_pll_clkc_data` for generic registration.

## Control flow
- There is no custom runtime probe logic in this file; `meson_clkc_mmio_probe()` handles registration using the declared clock array.
- The fixed PLL path is modeled as a read-only DCO plus a gated output and then a set of fixed-factor plus gated branch clocks.
- The HiFi PLL is the only programmable PLL in this file and uses `meson_clk_pll_ops` with an explicit init register sequence.
- A standard `platform_driver` binds the provider to `"amlogic,a1-pll-clkc"`.

## Dependencies
- Meson PLL/regmap helper code, generic MMIO clock-controller probe support, and A1 PLL DT clock bindings.

## Integration points
- Supplies `"fclk_div2"`, `"fclk_div3"`, `"fclk_div5"`, `"fclk_div7"`, and `"hifi_pll"` parents used heavily by A1 peripheral clock definitions.
- Consumed as a standalone DT clock provider through the A1 PLL compatible string.

## Risks
- Several derived clocks are marked `CLK_IS_CRITICAL` because boot firmware relies on them; handing those off incorrectly can destabilize DDR, APB, or AXI paths.
- The HiFi PLL depends on a hard-coded initialization sequence, so hardware revisions that need different values would require a descriptor change rather than a generic fallback.
- The file assumes its firmware-named inputs (`"fixpll_in"` and `"hifipll_in"`) are already available.

## Test/build signals
- Built only when the A1 PLL Kconfig symbol is enabled and registered through a standard OF platform driver.
- No local tests exist; probe success and valid derived parent clocks for the A1 peripheral controller are the practical runtime signals.
- `MODULE_IMPORT_NS("CLK_MESON")` shows reliance on shared Meson clock helper infrastructure.
