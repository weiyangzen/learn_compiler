# Research: sources/linux/drivers/clk/qcom/dispcc-sm6375.c

## Purpose
This file implements the SM6375 display clock controller. Compared with the DP-capable variants, it provides a simpler single-DSI display clock tree with one Lucid PLL, one MDSS GDSC, and the core/RSCC reset lines.

## Important APIs and data structures
- `struct clk_alpha_pll disp_cc_pll0` represents the Lucid PLL configured for a 615 MHz operating point by `disp_cc_pll0_config`.
- `struct clk_rcg2` instances cover AHB, byte, ESC, MDP, pixel, rotator, vsync, and reference clock roots.
- `struct clk_regmap_div disp_cc_mdss_byte0_div_clk_src` creates the byte-interface divider.
- `struct clk_branch` instances expose leaf clocks for the MDSS pipeline, including `disp_cc_mdss_non_gdsc_ahb_clk`, `disp_cc_mdss_rscc_ahb_clk`, `disp_cc_sleep_clk`, and a critical `disp_cc_xo_clk`.
- `struct gdsc mdss_gdsc` models the sole power domain.
- `disp_cc_sm6375_clocks`, `disp_cc_sm6375_resets`, `disp_cc_sm6375_gdscs`, and `disp_cc_sm6375_desc` connect the topology to the Qualcomm clock core.
- Probe relies on `qcom_cc_map()`, `clk_lucid_pll_configure()`, and `qcom_cc_really_probe()`.

## Control flow
The file defines a parent graph using crystal, GPLL, PLL, and DSI PHY sources, then maps supported frequencies onto the RCG blocks. Branch clocks are collected into `disp_cc_sm6375_clocks`, along with the PLL and support clocks. `disp_cc_sm6375_probe()` maps the hardware register space, programs the Lucid PLL, and calls `qcom_cc_really_probe()` to register the controller. No variant-specific adjustments or additional probe-side register pokes are present.

## Dependencies
- Qualcomm clock helper infrastructure from `clk-alpha-pll.h`, `clk-branch.h`, `clk-rcg.h`, `clk-regmap-divider.h`, `common.h`, `gdsc.h`, and `reset.h`.
- DT bindings from `dt-bindings/clock/qcom,sm6375-dispcc.h`.
- External parent clocks `bi_tcxo`, `gcc_disp_gpll0_clk`, and DSI0 PHY byte/DSI outputs.
- Regmap and common clock framework support in the kernel core.

## Integration points
- Exports the display clock IDs consumed by the SM6375 display stack, including the support sleep/XO clocks in addition to MDSS functional clocks.
- Publishes reset controls for `DISP_CC_MDSS_CORE_BCR` and `DISP_CC_MDSS_RSCC_BCR`.
- Publishes one `mdss_gdsc` power domain with hardware-controlled sequencing.
- Integrates directly with the DSI0 PHY for byte and pixel clock generation; there is no DP or secondary DSI path in this file.
- Marks the XO branch critical, signaling integration expectations that the reference clock must persist even when functional display paths idle.

## Risks
- The PLL frequency table for `disp_cc_mdss_mdp_clk_src` lists multiple output frequencies derived from the same parent/divider notation, so mistakes in clock framework interpretation or future edits can obscure the real target rates.
- `disp_cc_mdss_byte0_clk_src` and `disp_cc_mdss_pclk0_clk_src` use parent-enable semantics, which makes them sensitive to DSI PHY registration and enable sequencing.
- The driver provides no runtime PM barriers; if future platforms gate the block before probe, the current access pattern would fail.
- Since the topology is simpler than nearby SoCs, copying features from richer drivers could accidentally introduce unsupported parents or reset assumptions.

## Test/build signals
- Static registration signals are the `disp_cc_sm6375_match_table`, `disp_cc_sm6375_desc`, and `module_platform_driver(disp_cc_sm6375_driver)`.
- Runtime bring-up consists of successful register mapping, PLL programming through `clk_lucid_pll_configure()`, and `qcom_cc_really_probe()` registration.
- There are no dedicated tests in the file; correctness is inferred from clean kernel build and successful probe on `qcom,sm6375-dispcc` hardware.
