# Research: sources/linux/drivers/clk/qcom/dispcc-qcm2290.c

## Purpose
This file implements the Qualcomm DISP_CC driver for QCM2290. It registers a compact display clock tree centered on one PLL and one display power domain, covering MDSS AHB, DSI byte/pixel/escape clocks, MDP, VSYNC, and the always-on sleep/XO roots needed for display operation.

## Important APIs and data structures
- `struct clk_alpha_pll disp_cc_pll0` plus `disp_cc_pll0_config` define a Spark-style PLL intended to run at 768 MHz.
- Parent maps and `clk_parent_data` use firmware names rather than DT indices, reflecting an older-style dependency model on `bi_tcxo`, `bi_tcxo_ao`, DSI PHY outputs, GCC display GPLL clocks, and `sleep_clk`.
- `struct clk_rcg2` source clocks drive byte, AHB, ESC, MDP, pclk, vsync, sleep, and XO domains.
- `struct clk_regmap_div disp_cc_mdss_byte0_div_clk_src` creates a software-controlled divider between the byte source and byte interface branch.
- `struct clk_branch` objects publish the functional gates for MDSS consumers and non-GDSC AHB access.
- `struct gdsc mdss_gdsc` models a single hardware-controlled display domain at `0x3000`.
- `disp_cc_qcm2290_clocks[]`, `disp_cc_qcm2290_resets[]`, and `disp_cc_qcm2290_gdscs[]` form the descriptor payload consumed by the framework.
- Probe uses `qcom_cc_map()`, `clk_alpha_pll_configure()`, `qcom_branch_set_clk_en()`, and `qcom_cc_really_probe()` directly instead of the higher-level `qcom_cc_probe()`.

## Control flow
The file first declares parents, source clocks, branch clocks, resets, GDSC data, and the top-level `qcom_cc_desc`. `disp_cc_qcm2290_probe()` then performs a manual bring-up sequence: map the controller registers with `qcom_cc_map()`, program `disp_cc_pll0` using `clk_alpha_pll_configure()`, force-enable the XO branch CBCR at `0x604c`, and finally call `qcom_cc_really_probe()` to register the descriptor contents. That explicit sequence matters because the PLL and always-on root are configured before the common registration path runs.

## Dependencies
- Linux and Qualcomm clock headers: `clk-alpha-pll.h`, `clk-branch.h`, `clk-rcg.h`, `clk-regmap.h`, `clk-regmap-divider.h`, `common.h`, `gdsc.h`, and `reset.h`.
- Device-tree binding constants from `dt-bindings/clock/qcom,dispcc-qcm2290.h`.
- External providers resolved by firmware names: TCXO variants, DSI PHY outputs, GPLL0 main/div clocks, and sleep clock.
- Qualcomm helper APIs `qcom_cc_map()` and `qcom_cc_really_probe()`.

## Integration points
- Matches `qcom,qcm2290-dispcc` through the OF device table.
- Publishes one reset, `DISP_CC_MDSS_CORE_BCR`, and one power domain, `MDSS_GDSC`.
- Exposes all DISP_CC clock IDs listed in `disp_cc_qcm2290_clocks[]` for MDSS and DSI consumers.
- Force-enables the XO clock branch during probe, which is an integration contract with the rest of the display stack rather than a consumer-managed clock.

## Risks
- Manual probe sequencing means this file duplicates framework responsibilities; changes in helper expectations could break it if the ordering stops matching what the hardware needs.
- Parent dependencies are named by string and not type-checked across files, so renaming an upstream clock provider can break resolution at runtime.
- The XO branch is made always-on with a raw register write; if the offset changes or the clock should become power-managed later, this code will silently diverge from hardware expectations.
- Only one GDSC and one reset are modeled, so hidden hardware dependencies outside this file may exist and be handled elsewhere.
- Rate tables are sparse; unsupported intermediate MDP/display rates must be supplied by parent reconfiguration or not at all.

## Test/build signals
- Build signal is compilation plus successful platform-driver registration through `module_platform_driver`.
- Probe success requires the controller to map cleanly, the PLL program without error reporting, and `qcom_cc_really_probe()` to register clocks/GDSCs/resets.
- A visible runtime signal is the unconditional enable of `DISP_CC_XO_CLK`, suggesting the platform depends on that root staying alive even with no explicit consumer votes.
- There are no in-file tests; display bring-up and stable DSI timing are the practical validation path.
