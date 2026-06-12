# Research: sources/linux/drivers/clk/qcom/dispcc-sm6125.c

## Purpose
This file implements the SM6125 display clock controller. It covers a single-PLL display clock tree with both DSI and DP-style outputs, one reset domain, and one MDSS GDSC for the SoC’s display engine.

## Important APIs and data structures
- `struct clk_alpha_pll disp_cc_pll0` is the central programmable PLL and is flagged `SUPPORTS_DYNAMIC_UPDATE`.
- `struct clk_rcg2` instances such as `disp_cc_mdss_dp_link_clk_src`, `disp_cc_mdss_dp_pixel_clk_src`, `disp_cc_mdss_mdp_clk_src`, and `disp_cc_mdss_rot_clk_src` describe the root topology and selectable rates.
- `struct clk_branch` leaves export AHB, byte, DP aux/crypto/link/pixel, ESC, MDP, LUT, non-GDSC, pixel, rotator, vsync, and XO clocks.
- `struct gdsc mdss_gdsc` models the sole MDSS power domain.
- `disp_cc_sm6125_clocks`, `disp_cc_sm6125_resets`, `disp_cc_sm6125_gdscs`, and `disp_cc_sm6125_desc` are the integration tables consumed by the common framework.
- Probe uses `qcom_cc_map()`, `clk_alpha_pll_configure()`, and `qcom_cc_really_probe()`.

## Control flow
The file statically declares parent maps for crystal, PLL, GCC GPLL, DP PHY, and DSI PHY inputs, then builds RCGs and branch clocks around those maps. `disp_cc_sm6125_probe()` performs the minimal bring-up sequence: map the register block, program `disp_cc_pll0` using the static `disp_cc_pll0_config`, and register all clocks, resets, and GDSCs through `qcom_cc_really_probe()`. There is no special always-on branch enable or runtime PM path.

## Dependencies
- Linux clock/regmap support and Qualcomm helper layers from `clk-alpha-pll.h`, `clk-branch.h`, `clk-rcg.h`, `clk-regmap.h`, `common.h`, `gdsc.h`, and `reset.h`.
- DT binding constants from `dt-bindings/clock/qcom,dispcc-sm6125.h`.
- Upstream parent clocks named in the parent data: `bi_tcxo`, `gcc_disp_gpll0_div_clk_src`, `dp_phy_pll_link_clk`, `dp_phy_pll_vco_div_clk`, and DSI PHY byte/DSI clocks.
- The Qualcomm common clock core for register mapping and registration.

## Integration points
- Exports a mixed DSI/DP display clock set that downstream MDSS, DSI, and DP blocks consume.
- Publishes reset `DISP_CC_MDSS_CORE_BCR`.
- Publishes one MDSS power domain through `mdss_gdsc`.
- Exports a critical `disp_cc_xo_clk` branch in the clock table, indicating consumers may depend on the reference clock remaining available.
- Relies on external DP and DSI PHY clock providers so that byte, link, crypto, and pixel clocks can resolve valid parents.

## Risks
- This file mixes DSI and DP topologies without any compatibility-dependent adjustments, so hardware variation must be fully captured by the binding and parent providers.
- The `disp_cc_xo_clk` branch is marked `CLK_IS_CRITICAL`, which avoids accidental shutdown but can hide integration issues where the clock is left on unnecessarily.
- `disp_cc_pll0` advertises dynamic update support; incorrect runtime rate changes from consumers could destabilize multiple downstream display paths.
- Absence of runtime PM means the driver assumes the register block is accessible whenever probe runs.

## Test/build signals
- Static build signals are the `disp_cc_sm6125_match_table`, `disp_cc_sm6125_desc`, and `module_platform_driver(disp_cc_sm6125_driver)` registration.
- Runtime success is straightforward: `qcom_cc_map()` must succeed, the PLL must configure, and `qcom_cc_really_probe()` must publish the clock controller.
- There are no embedded tests or diagnostics beyond framework return codes, so validation depends on successful build and probe on `qcom,sm6125-dispcc` hardware.
