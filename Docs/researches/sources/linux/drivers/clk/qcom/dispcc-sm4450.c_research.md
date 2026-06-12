# Research: sources/linux/drivers/clk/qcom/dispcc-sm4450.c

## Purpose
This file implements the display clock controller for SM4450. It defines a dual-PLL DISP_CC block, clock sources and gates for the main MDSS pipeline, two MDSS power domains, and the reset layout needed to bring the display controller online.

## Important APIs and data structures
- `struct clk_alpha_pll disp_cc_pll0` and `disp_cc_pll1` describe two Lucid Evo PLLs sourced from `DT_BI_TCXO`.
- `disp_cc_pll0_config` is reused to program both PLLs in probe, even though the parent graph distinguishes `PLL0` and `PLL1`.
- `struct clk_rcg2` instances provide the source selectors for AHB, byte, ESC, MDP, pixel, rotator, vsync, sleep, and XO clocks.
- `struct clk_branch` instances expose leaf clocks such as `disp_cc_mdss_ahb1_clk`, `disp_cc_mdss_mdp1_clk`, `disp_cc_mdss_non_gdsc_ahb_clk`, and `disp_cc_mdss_vsync1_clk`.
- `struct gdsc disp_cc_mdss_core_gdsc` and `disp_cc_mdss_core_int2_gdsc` model two independently managed MDSS power domains.
- `disp_cc_sm4450_clocks`, `disp_cc_sm4450_resets`, and `disp_cc_sm4450_desc` package the topology for the Qualcomm common clock core.
- Probe uses `qcom_cc_map()`, `clk_lucid_evo_pll_configure()`, `qcom_branch_set_clk_en()`, and `qcom_cc_really_probe()`.

## Control flow
Most of the file is static topology: parent maps select between crystal, PLL, PHY, and sleep clock inputs; frequency tables constrain programmable rates; branch clocks export gateable endpoints. `disp_cc_sm4450_probe()` maps the controller registers, configures both PLLs, then forces two always-on branches with `qcom_branch_set_clk_en()` for the sleep and XO clocks before delegating final registration to `qcom_cc_really_probe()`. The device binds only to `qcom,sm4450-dispcc` through its match table and is published as a standard platform driver module.

## Dependencies
- Qualcomm clock framework helpers from `clk-alpha-pll.h`, `clk-pll.h`, `clk-branch.h`, `clk-rcg.h`, `clk-regmap.h`, `clk-regmap-divider.h`, `common.h`, `gdsc.h`, and `reset.h`.
- DT binding constants from `dt-bindings/clock/qcom,sm4450-dispcc.h`.
- External providers for `bi_tcxo`, `bi_tcxo_ao`, `sleep_clk`, the DSI0 PHY outputs, and any consumers of exported DISP_CC clocks.
- Regmap-backed MMIO access for the controller register range up to `0x11008`.

## Integration points
- Exports a clock table that includes duplicated “main” and “int2” style clocks such as `AHB1`, `MDP1`, `ROT1`, and `VSYNC1`, matching the dual-MDSS-domain hardware split.
- Publishes reset controls for `MDSS_CORE_BCR`, `MDSS_CORE_INT2_BCR`, and `MDSS_RSCC_BCR`.
- Publishes two GDSCs that higher-level display drivers must power as needed.
- Depends on DSI PHY byte and DSI clocks for byte, ESC, and pixel clock generation.
- Forces the sleep and XO branches on in probe, which couples this driver to any power-management expectations around those reference clocks.

## Risks
- Probe configures `disp_cc_pll1` with `disp_cc_pll0_config` instead of a distinct `pll1` config object. That may be intentional if both PLLs are identical, but it is a maintenance hazard because later tuning of one PLL can unintentionally affect the other.
- The always-on clock enables are hardcoded by register address (`0xe070` and `0xe054`), so register layout drift would be difficult to detect at compile time.
- The XO source uses `DT_BI_TCXO_AO` while most other roots use `DT_BI_TCXO`; a board DTS that omits the always-on reference would break a critical support clock path.
- The driver does not use runtime PM, so probe assumes the controller is immediately accessible and safe to touch.

## Test/build signals
- Build and registration signals are the `disp_cc_sm4450_match_table`, the populated `qcom_cc_desc`, and `module_platform_driver(disp_cc_sm4450_driver)`.
- Runtime success requires both PLL programming calls to succeed, the forced-on branches to be writable, and `qcom_cc_really_probe()` to register all clocks, resets, and GDSCs.
- No local tests exist; practical validation is successful kernel build plus probe on `qcom,sm4450-dispcc` platforms with working DSI PHY dependencies.
