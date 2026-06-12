# Research: sources/linux/drivers/clk/qcom/dispcc-sm6350.c

## Purpose
This file implements the SM6350 display clock controller, covering the DISP_CC Fabia PLL, DSI and DP-facing clock roots, reset lines for the core and RSCC blocks, and a single MDSS GDSC.

## Important APIs and data structures
- `struct clk_alpha_pll disp_cc_pll0` is a Fabia PLL configured by `disp_cc_pll0_config`.
- `struct clk_rcg2` objects define roots for AHB, byte, DP aux/crypto/link/pixel, ESC, MDP, pixel, rotator, RSCC vsync, and vsync clocks.
- `struct clk_regmap_div` objects `disp_cc_mdss_byte0_div_clk_src` and `disp_cc_mdss_dp_link_div_clk_src` handle read-only or derived divider paths.
- `struct clk_branch` leaves export the gateable MDSS clocks, including `disp_cc_mdss_non_gdsc_ahb_clk`, `disp_cc_mdss_rscc_ahb_clk`, and `disp_cc_sleep_clk`/`disp_cc_xo_clk`.
- `struct gdsc mdss_gdsc` models the display power domain with retention support.
- `disp_cc_sm6350_desc` packages the clock, reset, GDSC, and regmap metadata for the common registration path.
- Probe uses `qcom_cc_map()`, `clk_fabia_pll_configure()`, and `qcom_cc_really_probe()`.

## Control flow
Static declarations dominate the file: parent maps select among crystal, PLL outputs, DP PHY outputs, DSI PHY outputs, and GCC display GPLL; frequency tables constrain each RCG. Those building blocks are exported through `disp_cc_sm6350_clocks`. At probe, `disp_cc_sm6350_probe()` maps the controller, programs `disp_cc_pll0`, and directly registers the controller through `qcom_cc_really_probe()` without variant patching, runtime PM, or always-on branch writes.

## Dependencies
- Qualcomm clock helper headers `clk-alpha-pll.h`, `clk-branch.h`, `clk-rcg.h`, `clk-regmap.h`, `clk-regmap-divider.h`, `common.h`, `gdsc.h`, and `reset.h`.
- Binding constants from `dt-bindings/clock/qcom,dispcc-sm6350.h`.
- Upstream providers for `bi_tcxo`, `gcc_disp_gpll0_clk`, DP PHY link/divider clocks, and DSI0 PHY byte/DSI clocks.
- Regmap-backed MMIO access to the DISP_CC region.

## Integration points
- Publishes a broad DP-capable clock set, including a dedicated DP link divider source that downstream DP interface clocks depend on.
- Publishes reset controls for `DISP_CC_MDSS_CORE_BCR` and `DISP_CC_MDSS_RSCC_BCR`.
- Publishes one retention-capable `mdss_gdsc` power domain.
- Exports sleep and XO branches in the clock table for reference-clock consumers outside the main GDSC-controlled path.
- Uses the common Qualcomm clock registration path with no additional SoC runtime hooks.

## Risks
- The file uses `clk_regmap_div_ro_ops` for `disp_cc_mdss_byte0_div_clk_src`, meaning software observes but does not control part of the hardware divider state; unexpected firmware or bootloader programming can influence downstream rates.
- Because DP and DSI outputs share one PLL and several shared branches, an aggressive rate change by one consumer can affect others unless higher layers coordinate usage carefully.
- The GDSC uses `RETAIN_FF_ENABLE` but not `HW_CTRL`, so power sequencing expectations differ from neighboring SoCs and could surprise maintainers copying patterns between files.
- The lack of runtime PM assumes the controller domain is powered and accessible during probe on all SM6350-based platforms.

## Test/build signals
- Build signals include the `disp_cc_sm6350_match_table`, populated `disp_cc_sm6350_desc`, and `module_platform_driver(disp_cc_sm6350_driver)`.
- Runtime success requires successful regmap creation, PLL programming, and `qcom_cc_really_probe()` registration of clocks, resets, and the GDSC.
- No explicit self-tests exist; validation is conventional kernel build coverage plus successful runtime bring-up on `qcom,sm6350-dispcc` systems.
