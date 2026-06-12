# Research: sources/linux/drivers/clk/qcom/dispcc0-sa8775p.c

## Purpose
This file implements the first SA8775P display clock-controller instance, matched by `qcom,sa8775p-dispcc0`. It describes the clock tree for MDSS instance 0, including its two DP transmitters, DSI byte/pixel paths, MDP clocks, RSCC support clocks, resets, and power domains, then registers that description with the shared Qualcomm clock-controller infrastructure.

## Important APIs and Data Structures
The file defines DT parent indexes for interface, TCXO, sleep, DP PHY, and DSI PHY clocks, then maps them into local parent selectors. Two LUCID_EVO PLLs, `mdss_0_disp_cc_pll0` and `mdss_0_disp_cc_pll1`, are the local high-speed roots.

Most of the implementation is a static description built from `struct clk_rcg2`, `struct clk_regmap_div`, and `struct clk_branch`. Compared with the SM8550/X1E80100 layout, this controller exports two DP blocks rather than four, but `dptx0` has four pixel outputs (`pixel0` through `pixel3`) while `dptx1` exposes two. The file also defines `mdss_0_disp_cc_mdss_pll_lock_monitor_clk` and `mdss_0_disp_cc_sm_obs_clk`, which are additional observability-related branches not present in the simpler mobile variants. `disp_cc_0_sa8775p_clocks[]` is the final exported clock registry, while `disp_cc_0_sa8775p_resets[]` and `disp_cc_0_sa8775p_gdscs[]` provide reset and power-domain metadata.

## Control Flow
`disp_cc_0_sa8775p_probe()` enables runtime PM, resumes the device, and maps registers with `qcom_cc_map()`. On mapping failure it drops the PM reference immediately and returns the mapping error. If mapping succeeds, it programs both local PLLs with `clk_lucid_evo_pll_configure()`, forces the sleep and XO branches on via `qcom_branch_set_clk_en()`, and registers the descriptor through `qcom_cc_really_probe()`. The function always releases the runtime-PM reference before returning.

Unlike the SM8550 and SM8750 files, probe does not call `regmap_update_bits()` on `DISP_CC_MISC_CMD`, so there is no explicit MDP clock-gating tweak in this variant.

## Dependencies
This file depends on the Linux common clock framework and Qualcomm helper layers from `clk-alpha-pll.h`, `clk-branch.h`, `clk-rcg.h`, `clk-regmap-divider.h`, `clk-regmap-mux.h`, `common.h`, `gdsc.h`, and `reset.h`. It also depends on `dt-bindings/clock/qcom,sa8775p-dispcc.h`.

Runtime dependencies include TCXO, always-on TCXO, sleep clock, DSI PHY outputs, and two DP PHY link/VCO-div parent sets. The controller also assumes instance-specific naming is preserved consistently, because every exported clock, GDSC, and PLL is prefixed with `mdss_0_`.

## Integration Points
The OF match table binds this file to the `dispcc0` hardware instance. The `qcom_cc_desc` is the core integration object and publishes clocks, resets, and GDSCs to the generic Qualcomm probe path. The file integrates with external display PHYs through the parent-data tables, with runtime PM through explicit get/put sequencing, and with system power domains through `mdss_0_disp_cc_mdss_core_gdsc` and `mdss_0_disp_cc_mdss_core_int2_gdsc`.

## Risks
This file is heavily parallel to `dispcc1-sa8775p.c`, so copy/paste drift is a real maintenance risk. The exported reset table includes only `MDSS_CORE_BCR` and `MDSS_RSCC_BCR` even though the file also models a second GDSC at `0xd000`; any future expectation that core-int2 needs an exposed reset would require careful reconciliation. The large number of near-identical DP pixel and crypto definitions also makes register-offset mistakes hard to spot. Because the file relies on instance-specific prefixes everywhere, any rename inconsistency would likely break dt-binding ID alignment or confuse consumers.

## Test and Build Signals
The file contains no local tests. Build-time signals come from the dt-binding include, the populated `disp_cc_0_sa8775p_clocks[]` array, the OF table, and the static `qcom_cc_desc`. Runtime signals are limited to runtime-PM success, successful register mapping, PLL programming, and descriptor registration. The presence of dedicated observability clocks (`pll_lock_monitor` and `sm_obs`) suggests hardware bring-up and debug use cases, but the file itself does not automate any validation around them.
