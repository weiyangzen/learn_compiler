# Research: sources/linux/drivers/clk/qcom/dispcc-sm8750.c

## Purpose
This file defines the display clock controller for `qcom,sm8750-dispcc`. It describes the display subsystem clock topology, reset lines, and GDSCs for the SoC, then performs the SoC-specific PLL and always-on setup needed before registering the controller with the shared Qualcomm clock framework.

## Important APIs and Data Structures
The top-level DT-parent and parent-selector enums define the external inputs and mux encodings the rest of the file relies on. Three PLLs anchor the tree: `disp_cc_pll0` and `disp_cc_pll1` use the TAYCAN_ELU type and TCXO as parent, while `disp_cc_pll2` uses the PONGO_ELU type and the sleep clock as parent. `disp_cc_pll2` also feeds a dedicated `disp_cc_osc_clk_src`, which is new compared with the older SM8550 layout.

The clock graph is built from `struct clk_rcg2`, `struct clk_regmap_div`, and `struct clk_branch` instances covering ESYNC, AHB, byte, DP, escape, MDP, pixel, VSYNC, OSC, sleep, XO, and RSCC-related clocks. `disp_cc_sm8750_clocks[]` exports that graph by dt-binding ID. `disp_cc_sm8750_resets[]` exposes three block resets. `mdss_gdsc` and `mdss_int2_gdsc` include explicit wait values and are exported through `disp_cc_sm8750_gdscs[]`. The final registration object is `disp_cc_sm8750_desc`.

## Control Flow
`disp_cc_sm8750_probe()` enables runtime PM, resumes the device, and maps its registers with `qcom_cc_map()`. It then programs the three PLLs with `clk_taycan_elu_pll_configure()` for PLL0/1 and `clk_pongo_elu_pll_configure()` for PLL2.

After PLL setup, the probe enables MDP clock gating through `regmap_update_bits()` on `DISP_CC_MISC_CMD`, then marks several branches always-on with `qcom_branch_set_clk_en()`: the sleep clock, XO clock, and two RSCC support clocks. Finally it registers the descriptor through `qcom_cc_really_probe()`. Any earlier failure drops the runtime-PM reference with the error path.

## Dependencies
The driver depends on Linux common-clock infrastructure plus Qualcomm helper layers from `common.h`, `clk-alpha-pll.h`, `clk-branch.h`, `clk-rcg.h`, `clk-regmap-divider.h`, `clk-regmap-mux.h`, `reset.h`, and `gdsc.h`. It also depends on `dt-bindings/clock/qcom,sm8750-dispcc.h`.

External parent clocks are supplied by TCXO, always-on TCXO, sleep clock, two DSI PHY PLLs, and four DP PHY link/VCO-div sources. The driver also depends on trust-zone ownership boundaries in the register block: its `regmap_config.max_register` stops at `0xf004`, and the comment notes that `0x10000`, `0x10004`, and possibly other addresses are reserved for TZ.

## Integration Points
Integration begins with the OF match table for `qcom,sm8750-dispcc`. The internal integration point is the `qcom_cc_desc`, which publishes clocks, resets, and GDSCs to the common Qualcomm registration path. The display subsystem integration surface is larger than in older drivers because this file exports ESYNC clocks, an oscillator clock sourced from PLL2, and three pixel clock sources (`pclk0`, `pclk1`, `pclk2`) in addition to the DP and DSI support clocks.

## Risks
This file has a dense and wide clock graph, so parent-map mistakes are easy to introduce. PLL2 is materially different from PLL0/1 because it is sleep-clock-derived and feeds `disp_cc_osc_clk_src`; edits that treat all PLLs uniformly would be risky. The source contains a TODO on `disp_cc_mdss_mdp_clk_src` saying downstream may vote through a new hardware block called `cesta` instead of direct clock management, which is a clear maintenance risk if upstream control expectations change. The restricted `max_register` range also means careless additions near the secure region could break access assumptions.

## Test and Build Signals
There are no built-in tests or self-checks beyond normal error returns. Build-time signals come from the dt-binding include, the populated clock array, and the module OF table. Runtime validation is effectively descriptor registration, PLL programming, always-on branch enables, and successful runtime-PM sequencing. The TZ-range comment is an additional maintenance signal that some registers are intentionally excluded from normal probing.
