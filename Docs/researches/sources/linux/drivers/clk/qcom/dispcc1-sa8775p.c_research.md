# Research: sources/linux/drivers/clk/qcom/dispcc1-sa8775p.c

## Purpose
This file implements the second SA8775P display clock-controller instance, matched by `qcom,sa8775p-dispcc1`. It is the sibling of the `dispcc0` driver and describes the clock, reset, and power-domain topology for MDSS instance 1 so the shared Qualcomm clock-controller code can register it.

## Important APIs and Data Structures
The file uses the same overall pattern as `dispcc0-sa8775p.c`: DT parent enums, local parent maps, two LUCID_EVO PLLs (`mdss_1_disp_cc_pll0` and `mdss_1_disp_cc_pll1`), a large set of `struct clk_rcg2` roots, `struct clk_regmap_div` dividers, and `struct clk_branch` gates. The exported tree covers AHB, byte, escape, DP auxiliary/crypto/link/pixel, pixel clocks for two DPTX blocks, MDP clocks, RSCC support clocks, VSYNC clocks, sleep/XO clocks, plus `mdss_1_disp_cc_mdss_pll_lock_monitor_clk` and `mdss_1_disp_cc_sm_obs_clk`.

The exported registries are `disp_cc_1_sa8775p_clocks[]`, `disp_cc_1_sa8775p_resets[]`, `disp_cc_1_sa8775p_gdscs[]`, and the final `disp_cc_1_sa8775p_desc`. The two GDSCs are `mdss_1_disp_cc_mdss_core_gdsc` at `0x9000` and `mdss_1_disp_cc_mdss_core_int2_gdsc` at `0xd000`.

## Control Flow
`disp_cc_1_sa8775p_probe()` follows the same sequence as the instance-0 driver: enable runtime PM, resume the block, map the controller registers through `qcom_cc_map()`, configure both local PLLs with `clk_lucid_evo_pll_configure()`, force the sleep and XO branches on, then call `qcom_cc_really_probe()` with the static descriptor. On regmap failure it drops the runtime-PM reference and exits immediately; otherwise it always releases the reference before returning the probe result.

Like the instance-0 file, this probe path contains no explicit `DISP_CC_MISC_CMD` clock-gating write, so the setup sequence is simpler than the SM8550/SM8750 drivers.

## Dependencies
Dependencies mirror the other SA8775P file: Linux common-clock and platform infrastructure, Qualcomm helper headers (`clk-alpha-pll.h`, `clk-branch.h`, `clk-rcg.h`, `clk-regmap-divider.h`, `clk-regmap-mux.h`, `common.h`, `gdsc.h`, `reset.h`), and `dt-bindings/clock/qcom,sa8775p-dispcc.h`.

The runtime parent graph depends on TCXO, always-on TCXO, sleep clock, DSI PHY PLL outputs, and two DP PHY parent groups. The implementation also depends on strict instance-1 naming consistency because all exported objects are keyed off the `mdss_1_` prefix.

## Integration Points
The main integration point is the OF match entry for `qcom,sa8775p-dispcc1`. The `qcom_cc_desc` then links the static clock tree into the Qualcomm common probe helpers. Downstream display components integrate through the exported DPTX link/pixel/interface clocks and the DSI byte/pixel/escape paths. Power-management integration flows through runtime PM and the two GDSC definitions.

## Risks
The main risk is duplication drift relative to `dispcc0-sa8775p.c`; the files are intentionally parallel, so future changes must be applied symmetrically unless the hardware instances truly diverge. There is also a small naming sharp edge: the sleep-clock parent data object is named `disp_cc_1_parent_data_7_ao` even though it points at `DT_SLEEP_CLK`, not an AO TCXO parent. That naming does not change behavior in this file, but it increases the chance of mistaken refactors. As with the other Qualcomm display clock files, the dt-binding ID order and the large number of repetitive branch definitions remain fragile maintenance points.

## Test and Build Signals
There are no built-in tests or probes beyond standard kernel error handling. Build-time confidence comes from the dt-binding include, the populated exported-clock array, and the OF table. Runtime confidence is limited to successful runtime-PM sequencing, regmap mapping, PLL configuration, always-on branch programming, and descriptor registration through `qcom_cc_really_probe()`. The debug-oriented `pll_lock_monitor` and `sm_obs` clocks provide useful hardware visibility but are not exercised automatically here.
