# Research: sources/linux/drivers/clk/meson/s4-peripherals.c

## Purpose
This file declares the Amlogic S4 peripheral clock controller as a large static `clk_regmap` graph and exposes it through a single MMIO-backed platform driver. It covers the non-PLL clock tree for the SoC: RTC-derived clocks, system clock views, video clocks, media/display clocks, bus gates, SD/eMMC, SPI, PWM, SAR ADC, demod, and many simple peripheral gates exported to device tree consumers through `dt-bindings/clock/amlogic,s4-peripherals-clkc.h`.

## Important APIs/Data Structures
The core data structure is `struct clk_regmap`, populated with `clk_regmap_gate_data`, `clk_regmap_mux_data`, `clk_regmap_div_data`, `meson_clk_dualdiv_data`, and `meson_vid_pll_div_data` depending on the hardware block. Helper macros `S4_COMP_SEL`, `S4_COMP_DIV`, `S4_COMP_GATE`, and `S4_PCLK` compress repetitive composite clock declarations. Parent relationships are expressed with `struct clk_parent_data`, while the exported provider is summarized by `s4_peripherals_hw_clks[]` and `s4_peripherals_clkc_data`.

## Control Flow
There is almost no imperative runtime logic in this file. Control flow is declarative: each clock instance names register offsets, bitfields, parent sets, and the `clk_ops` implementation it relies on. At probe time, `meson_clkc_mmio_probe` walks `s4_peripherals_clkc_data`, maps the controller registers, initializes every `clk_hw` in `s4_peripherals_hw_clks[]`, and registers them as a onecell provider for the `amlogic,s4-peripherals-clkc` compatible.

## Dependencies
The file depends on the Linux common clock framework (`linux/clk-provider.h`), OF/platform glue, Meson regmap helpers in `clk-regmap.h`, dual-divider support from `clk-dualdiv.h`, video PLL divider support from `vid-pll-div.h`, and generic controller registration from `meson-clkc-utils.h`. Individual clocks reuse shared ops from other Meson sources such as `clk_regmap_gate_ops`, `clk_regmap_divider_ops`, `meson_clk_dualdiv_ops`, and `meson_vid_pll_div_ro_ops`.

## Integration Points
It integrates upward with the DT binding header `amlogic,s4-peripherals-clkc.h`, which defines the `CLKID_*` indexes used by consumers and by `s4_peripherals_hw_clks[]`. It integrates sideways with the PLL provider because many parent clocks are named firmware inputs such as `gp0_pll`, `hifi_pll`, `mpll1`, `fclk_div*`, and `hdmi_pll`; those must exist as separate providers before the peripheral tree can resolve rates correctly. The video subtree also depends on helper drivers in `vclk.c`, `vid-pll-div.c`, and `sclk-div.c` when similar hardware blocks are reused elsewhere in the Meson clock family.

## Risks
The file is register-dense and mostly table-driven, so the biggest risk is silent misdescription: a wrong bit shift, parent ordering mistake, or bad `CLKID_*` mapping yields wrong clocks without compile-time detection. The `vid_pll_div` node is explicitly wired to `meson_vid_pll_div_ro_ops` with a TODO comment about writable ops, so rate control for that path is intentionally constrained. Because many clocks use `CLK_SET_RATE_PARENT`, mistakes can propagate into upstream PLLs and affect unrelated consumers.

## Test/Build Signals
Successful compilation requires the Meson clock support objects that provide the referenced ops and helper structures. Runtime validation signals are DT probe success for `amlogic,s4-peripherals-clkc`, correct publication of all `CLKID_*` entries in `/sys/kernel/debug/clk/clk_summary`, and expected rates for representative branches such as `rtc`, `sys_clk`, `vid_pll`, `vclk`, `sd_emmc_*`, and PWM outputs. Failures are likely to appear as missing consumers, impossible parent/rate combinations, or broken display/media bring-up rather than unit-test style errors.
