# Research: sources/linux/drivers/clk/meson/meson8-ddr.c

## Purpose
This file defines a minimal MMIO-backed DDR clock controller for Meson8 and Meson8b. It exposes the DDR PLL DCO and its post-divider as clock provider outputs and delegates almost all registration work to the shared Meson clock utility layer.

## Important APIs/data structures
- `struct clk_regmap meson8_ddr_pll_dco`: read-only PLL DCO definition using `struct meson_clk_pll_data`.
- `struct clk_regmap meson8_ddr_pll`: read-only power-of-two divider on top of the DCO.
- `meson8_ddr_hw_clks[]`: sparse clock ID table keyed by `dt-bindings/clock/meson8-ddr-clkc.h`.
- `struct meson_clkc_data meson8_ddr_clkc_data`: provider metadata for the common probe helper.
- `meson8_ddr_clkc_match_table[]`: binds both `"amlogic,meson8-ddr-clkc"` and `"amlogic,meson8b-ddr-clkc"` to the same clock description.

## Control flow
1. The file statically declares the DDR PLL DCO sourced from `"xtal"`.
2. A read-only divider clock derives `ddr_pll` from `ddr_pll_dco`.
3. `meson8_ddr_hw_clks[]` maps the two exported IDs to those hardware nodes.
4. The platform driver uses `meson_clkc_mmio_probe()`, which maps the DDR clock block MMIO resource, creates a regmap, registers both clocks, and publishes an OF provider.
5. `builtin_platform_driver()` makes the driver available during built-in kernel initialization.

## Dependencies
- Internal headers: `clk-regmap.h`, `clk-pll.h`, `meson-clkc-utils.h`.
- Kernel frameworks: common clock framework, platform driver core.
- DT binding IDs: `dt-bindings/clock/meson8-ddr-clkc.h`.

## Integration points
- Depends entirely on the shared MMIO probe path in `meson-clkc-utils.c`.
- Exposes DDR clock IDs to DT consumers on Meson8 and Meson8b systems.
- Assumes the DDR clock block is described as an MMIO resource rather than a parent syscon.

## Risks
- Both clocks are read-only from CCF’s perspective, so software cannot retune DDR PLL state through this driver.
- The file exports only two clock IDs; consumers needing more granular DDR clocking information must rely on hardware state elsewhere.
- Using one data table for both Meson8 and Meson8b assumes the relevant DDR register layout is identical.

## Test/build signals
- Build signal: successful compilation confirms compatibility with the shared MMIO probe helper and PLL data structures.
- Probe signal: runtime success depends on a valid memory resource and compatible string.
- Functional signal: consumers should resolve `DDR_CLKID_DDR_PLL_DCO` and `DDR_CLKID_DDR_PLL` and observe rates derived from the active DDR PLL registers.
