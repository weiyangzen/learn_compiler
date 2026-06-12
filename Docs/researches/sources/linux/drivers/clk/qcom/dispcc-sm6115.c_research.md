# Research: sources/linux/drivers/clk/qcom/dispcc-sm6115.c

## Purpose
This file implements the SM6115 display clock controller. It provides the PLL, root clock generators, dividers, branch gates, one reset line, and one MDSS power domain needed for the simplified single-DSI display subsystem on this SoC.

## Important APIs and data structures
- `struct clk_alpha_pll disp_cc_pll0` plus `struct clk_alpha_pll_postdiv disp_cc_pll0_out_main` form the core programmable high-speed source.
- `struct clk_rcg2` blocks such as `disp_cc_mdss_ahb_clk_src`, `disp_cc_mdss_mdp_clk_src`, `disp_cc_mdss_pclk0_clk_src`, and `disp_cc_sleep_clk_src` describe source selection and supported rates.
- `struct clk_regmap_div disp_cc_mdss_byte0_div_clk_src` divides the byte clock for interface use.
- `struct clk_branch` leaves provide gateable AHB, byte, ESC, MDP, LUT, non-GDSC, pixel, rotator, vsync, and sleep clocks.
- `struct gdsc mdss_gdsc` exposes the sole display power domain.
- `disp_cc_sm6115_clocks`, `disp_cc_sm6115_resets`, and `disp_cc_sm6115_desc` integrate the topology with the common Qualcomm clock core.
- Probe relies on `qcom_cc_map()`, `clk_alpha_pll_configure()`, `qcom_branch_set_clk_en()`, and `qcom_cc_really_probe()`.

## Control flow
The file first defines parent maps for crystal, GPLL, sleep, and DSI PHY inputs, then associates frequency tables with RCG blocks to constrain programmable rates. Those sources feed branch clocks collected into `disp_cc_sm6115_clocks`. In `disp_cc_sm6115_probe()`, the driver maps registers, configures `disp_cc_pll0`, forces the XO clock branch on with `qcom_branch_set_clk_en(regmap, 0x604c)`, and calls `qcom_cc_really_probe()`. Unlike many peers, the probe keeps an explicit error path that logs a failure message before returning.

## Dependencies
- Qualcomm clock framework components from `clk-alpha-pll.h`, `clk-branch.h`, `clk-rcg.h`, `clk-regmap.h`, `clk-regmap-divider.h`, `common.h`, `gdsc.h`, and `reset.h`.
- DT bindings from `dt-bindings/clock/qcom,sm6115-dispcc.h`.
- External parent providers for `bi_tcxo`, `sleep_clk`, `dsi0_phy_pll_out_byteclk`, `dsi0_phy_pll_out_dsiclk`, and `gpll0_disp_div`.
- Regmap support for the MMIO clock controller block.

## Integration points
- Exports DISP_CC clock IDs for consumers in the SM6115 display stack, including `PLL0_OUT_MAIN` as a named output alongside the standard MDSS branches.
- Publishes reset `DISP_CC_MDSS_CORE_BCR`.
- Publishes one GDSC, `mdss_gdsc`, used to gate the display power island.
- Uses DSI PHY outputs as parents for byte and pixel clock generation and GCC’s display GPLL divider for the AHB path.
- Forces the XO support clock on during probe, which supports always-available register access for dependent display logic.

## Risks
- Several byte and pixel clock sources require parent enabling or no-cache rate reads, which indicates sensitivity to PHY readiness and hardware-owned rate changes.
- `mdss_gdsc` uses only `HW_CTRL` without explicit GDSCR polling flags, so integration assumes hardware sequencing is reliable on all deployed variants.
- The forced-on XO branch is encoded by raw register offset, creating a maintenance risk if derived hardware ever reuses the file with a shifted layout.
- The driver has no runtime PM, so any platform that requires an explicit power-up step before register access would need integration elsewhere.

## Test/build signals
- Kernel integration points are the `disp_cc_sm6115_match_table`, `module_platform_driver(disp_cc_sm6115_driver)`, and the fully populated `qcom_cc_desc`.
- Runtime success requires register mapping, PLL programming, and branch enabling to complete before `qcom_cc_really_probe()` registers the controller.
- The only in-file diagnostic is `dev_err()` on registration failure; there are no unit tests or self-checks beyond normal kernel build and probe behavior.
