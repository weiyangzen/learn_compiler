# Research: sources/linux/drivers/clk/qcom/dispcc-sm8550.c

## Purpose
This file implements the Qualcomm display clock controller driver for the SM8550 family, with explicit runtime variants for `qcom,sm8550-dispcc`, `qcom,sm8650-dispcc`, and `qcom,sar2130p-dispcc`. Its job is to describe the display clock tree, register resets and power domains, program the local PLLs, and hand the completed descriptor to the common Qualcomm clock-controller probe path.

## Important APIs and Data Structures
`enum` blocks at the top define DT parent indexes and internal parent IDs; the comment states these must stay aligned with the dt-binding clock order. The driver builds the tree out of `struct clk_alpha_pll`, `struct clk_rcg2`, `struct clk_regmap_div`, `struct clk_branch`, `struct gdsc`, and a final `struct qcom_cc_desc`.

Two local PLLs are modeled as `disp_cc_pll0` and `disp_cc_pll1`, both using the LUCID_OLE register layout and `clk_alpha_pll_reset_lucid_ole_ops`. Clock sources are then composed into a large MDSS clock graph: AHB, byte, pixel, escape, vsync, MDP, sleep, RSCC, and four DisplayPort transmit pipelines with link, auxiliary, crypto, pixel, divider, and USB-router interface branches. `disp_cc_sm8550_clocks[]` is the exported registry keyed by dt-binding IDs. `disp_cc_sm8550_resets[]` exposes core, core-int2, and RSCC block resets. `disp_cc_sm8550_gdscs[]` exposes two hardware-controlled GDSCs: `mdss_gdsc` at `0x9000` and `mdss_int2_gdsc` at `0xb000`.

## Control Flow
Probe starts in `disp_cc_sm8550_probe()`. It enables runtime PM with `devm_pm_runtime_enable()` and powers the device with `pm_runtime_resume_and_get()`. It then maps the controller registers through `qcom_cc_map()`.

After mapping, the probe mutates static configuration for compatible-specific behavior. For `sm8650`, it raises `lucid_ole_vco[0].max_freq`, swaps the MDP frequency table to `ftbl_disp_cc_mdss_mdp_clk_src_sm8650`, and rewires `disp_cc_mdss_dptx1_usb_router_link_intf_clk` to use the link-divider output as its parent. For `sar2130p`, it changes PLL0 and PLL1 user-control fields and replaces the MDP table with `ftbl_disp_cc_mdss_mdp_clk_src_sar2130p`.

The driver then programs both PLLs with `clk_lucid_ole_pll_configure()`, enables MDP clock gating with `regmap_update_bits()` on `DISP_CC_MISC_CMD`, forces the XO branch on with `qcom_branch_set_clk_en()`, and finally registers the whole descriptor via `qcom_cc_really_probe()`. Error handling unwinds by dropping the runtime-PM reference.

## Dependencies
The file depends on the Linux common clock framework headers plus Qualcomm clock helpers from `common.h`, `clk-alpha-pll.h`, `clk-branch.h`, `clk-rcg.h`, `clk-regmap-divider.h`, `clk-regmap-mux.h`, `reset.h`, and `gdsc.h`. It also depends on dt-binding IDs from `dt-bindings/clock/qcom,sm8550-dispcc.h`.

At runtime, many clock parents come from outside this block: TCXO, always-on TCXO, sleep clock, two DSI PHY PLL outputs, and up to four DP PHY link/VCO-div clocks. The driver assumes those external providers exist and that their ordering matches the top-level DT parent enum.

## Integration Points
The platform-driver match table is the entry point from device tree. The integration contract with the rest of the kernel is the `qcom_cc_desc`, which publishes clocks, resets, and GDSCs to the Qualcomm common-clock registration layer. Integration with display PHY drivers happens through the parent-data tables that reference DSI and DP PHY clock outputs. Integration with runtime PM is mandatory because probe powers the block before touching registers and releases the reference after registration.

## Risks
The file mutates static global configuration during probe based on the matched compatible. That is fine for a single instance, but it tightly couples variant behavior to probe ordering and makes later refactors around multi-instance safety more delicate. The DT parent enums and exported clock-array order are contract-sensitive; changing either without synchronizing the dt-binding header would silently mis-register clocks. The `sm8650` path rewires one branch parent in-place, which is easy to miss during later edits. Large numbers of branch/source definitions also make register-offset collisions or copy/paste mistakes hard to audit manually.

## Test and Build Signals
There are no dedicated tests in the file and no local assertions beyond standard error handling. Build-time confidence comes from the dt-binding include, the clock-ID array initializers, and the statically constructed `qcom_cc_desc`. Runtime signals are limited to whether runtime PM succeeds, register mapping succeeds, PLL programming runs, and `qcom_cc_really_probe()` accepts the descriptor. The module metadata and OF match table show this file is intended to build as a normal platform driver module.
