# Research: sources/linux/drivers/clk/qcom/dispcc-x1e80100.c

## Purpose
This file implements the display clock controller for `qcom,x1e80100-dispcc`. It defines the display clock tree, reset controls, and power domains for the X1E80100 display block and registers them with the Qualcomm common clock controller framework during early subsystem initialization.

## Important APIs and Data Structures
The file starts with DT-parent and parent-selector enums that encode the external clock inputs and local mux values. Two PLLs, `disp_cc_pll0` and `disp_cc_pll1`, are defined with the LUCID_OLE register type and reset ops. They feed the AHB and MDP source clocks, while DP/DSI PHY outputs provide byte, pixel, and link-path parents.

The clock graph is built from the standard Qualcomm structures: `struct clk_rcg2` for root generators, `struct clk_regmap_div` for byte/link dividers, `struct clk_branch` for gates, `struct gdsc` for power domains, and `struct qcom_reset_map` for reset control. `disp_cc_x1e80100_clocks[]` exports the registered clocks, `disp_cc_x1e80100_resets[]` exposes both block resets and three USB-router interface asynchronous resets, and `disp_cc_x1e80100_gdscs[]` publishes two GDSCs.

## Control Flow
`disp_cc_x1e80100_probe()` enables runtime PM, powers the device, and maps registers via `qcom_cc_map()`. It then programs the two PLLs with `clk_lucid_evo_pll_configure()`, enables MDP clock gating by writing `DISP_CC_MISC_CMD`, forces the sleep and XO branches on with `qcom_branch_set_clk_en()`, and hands the finished descriptor to `qcom_cc_really_probe()`. The error path releases the runtime-PM reference with `pm_runtime_put_sync()`.

The driver registration path differs from the other files in this work item: it uses explicit `platform_driver_register()` from a `subsys_initcall()` and unregisters in `module_exit()`, rather than using `module_platform_driver()`. That makes this controller available earlier during boot.

## Dependencies
The file depends on common Linux clock and platform infrastructure plus Qualcomm support code from `common.h`, `clk-alpha-pll.h`, `clk-branch.h`, `clk-rcg.h`, `clk-regmap-divider.h`, `reset.h`, and `gdsc.h`. It also depends on `dt-bindings/clock/qcom,x1e80100-dispcc.h`.

Runtime dependencies include TCXO, always-on TCXO, sleep clock, DSI PHY outputs, and four DP PHY link/VCO-div outputs. The driver also expects the Qualcomm common-clock helpers to understand the mixed PLL setup encoded in the source.

## Integration Points
The OF table binds the controller to `qcom,x1e80100-dispcc`. The `qcom_cc_desc` then integrates the file with the generic Qualcomm clock registration layer. Display-side integration happens through exported byte, pixel, escape, RSCC, and DP interface clocks. Reset integration is slightly richer here than in the other files because the descriptor includes dedicated resets for DPTX USB-router link-interface clock blocks, not just top-level display resets.

## Risks
The PLL setup is delicate: the PLL objects use the LUCID_OLE register type and reset ops, but probe programs them through `clk_lucid_evo_pll_configure()`. That combination may be intentional for this SoC, but it is easy to break during refactoring if someone assumes the configure helper must match the PLL type name. The reset table includes bit-level reset entries inside branch registers, so register-layout changes would have wider consequences than simple BCR moves. Like the other display CC files, the parent-order contract with the dt-binding header is fragile.

## Test and Build Signals
The file provides no dedicated tests. Build-time signals are the dt-binding include, the explicit OF table, and the fully populated `qcom_cc_desc`. Runtime signals are successful runtime-PM sequencing, successful regmap mapping, PLL configuration, always-on branch enables, and acceptance by `qcom_cc_really_probe()`. The use of `subsys_initcall()` is itself a boot-order signal: this driver is expected to be available before ordinary module init timing.
