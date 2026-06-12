# Research: sources/linux/drivers/clk/qcom/dispcc-sm7150.c

## Purpose
This file implements the SM7150 display clock controller. It supports a richer display topology than the midrange single-DSI variants, including dual DSI byte/pixel paths, DisplayPort clocks, RSCC support, one MDSS GDSC, and an always-on XO support path.

## Important APIs and data structures
- `struct clk_alpha_pll dispcc_pll0` models the Fabia PLL configured by `dispcc_pll0_config`.
- `struct clk_rcg2` instances define root clocks for AHB, dual byte clocks, DP aux/crypto/link/pixel clocks, ESC clocks, MDP, pixel, rotator, sleep, XO, and vsync.
- `struct clk_regmap_div` instances `dispcc_mdss_byte{0,1}_div_clk_src` divide the byte clocks for interface branches.
- `struct clk_branch` leaf gates export the functional MDSS clocks, RSCC clocks, non-GDSC AHB clock, and support clocks.
- `struct gdsc mdss_gdsc` exposes the main power domain.
- `dispcc_sm7150_desc` packages the clock, reset, GDSC, and regmap metadata.
- Probe uses `qcom_cc_map()`, `clk_fabia_pll_configure()`, `regmap_update_bits()`, `qcom_branch_set_clk_en()`, and `qcom_cc_really_probe()`.

## Control flow
Static parent maps describe how the controller can source clocks from TCXO, GPLL, dual DSI PHYs, DP PHY clocks, and the chip sleep clock. Frequency tables then constrain rate-programmable RCGs. The probe path is short but opinionated: `dispcc_sm7150_probe()` maps the controller, configures the PLL, enables hardware clock gating for DSI and MDP clocks with `regmap_update_bits(regmap, 0x8000, 0x7f0, 0x7f0)`, forces the XO branch on with `qcom_branch_set_clk_en(regmap, 0x605c)`, and finally calls `qcom_cc_really_probe()`.

## Dependencies
- Qualcomm clock helper stack from `clk-alpha-pll.h`, `clk-branch.h`, `clk-rcg.h`, `clk-regmap.h`, `clk-regmap-divider.h`, `common.h`, `gdsc.h`, and `reset.h`.
- DT binding constants from `dt-bindings/clock/qcom,sm7150-dispcc.h`.
- External producers for `bi_tcxo`, `bi_tcxo_ao`, `gcc_disp_gpll0_clk`, `chip_sleep_clk`, dual DSI PHY outputs, and DP PHY link/divider outputs.
- Regmap-backed MMIO access and the generic Qualcomm common clock registration layer.

## Integration points
- Exports a large clock table spanning dual-DSI and DP display paths, making this file a bridge between multiple PHY providers and the display stack.
- Publishes reset `DISPCC_MDSS_CORE_BCR`.
- Publishes one `mdss_gdsc` power domain.
- Forces the XO support clock on and explicitly enables hardware clock gating for selected functional blocks, affecting platform power behavior outside simple registration.
- Uses `DISPCC_*` naming in binding and exported IDs rather than `DISP_CC_*`, which matters when correlating this file with DT bindings and consumers.

## Risks
- The probe path mixes static registration with hardcoded register pokes, so derivative SoCs reusing the file would need careful review of `0x8000` and `0x605c`.
- Dual DSI and DP topologies increase parent-resolution risk; a missing PHY provider can break only part of the clock tree and be harder to diagnose.
- The always-on XO branch can hide bugs where consumers rely on a support clock that should have been modeled explicitly.
- There is no runtime PM guard around probe-time register access.

## Test/build signals
- Build and registration signals are the `dispcc_sm7150_match_table`, `dispcc_sm7150_desc`, and `module_platform_driver(dispcc_sm7150_driver)`.
- Runtime success requires successful PLL configuration, the hardware-gating write, the forced-on XO write, and `qcom_cc_really_probe()` registration.
- The file has no dedicated self-tests; effective validation is successful build plus runtime probe on `qcom,sm7150-dispcc` platforms with working PHY dependencies.
