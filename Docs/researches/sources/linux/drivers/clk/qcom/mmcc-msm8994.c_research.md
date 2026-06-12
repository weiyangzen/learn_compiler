# Research: sources/linux/drivers/clk/qcom/mmcc-msm8994.c

## Purpose
This file implements the Qualcomm Multimedia Clock Controller driver for the MSM8994 family, with runtime branching for the reduced MSM8992 variant. It defines multimedia PLLs, root clock generators, branch gates, reset lines, and multimedia power domains, then registers them with the common Qualcomm clock-controller framework so camera, display, video, GPU, and face-detection blocks can consume stable clock and power resources.

## Important APIs/Data Structures
- `struct clk_alpha_pll` and `struct clk_alpha_pll_postdiv` describe the MMPLLs (`mmpll0_early` through `mmpll5_early`, plus postdiv outputs) that feed most high-rate multimedia clocks. The driver uses `clk_alpha_pll_regs[CLK_ALPHA_PLL_TYPE_DEFAULT]` and `clk_alpha_pll_configure()` to program them.
- `struct parent_map` and `struct clk_parent_data` arrays model mux options such as XO, GPLL0, MMPLLs, DSI PLLs, DSI byte clocks, and HDMI PLL. These parent sets are reused across many `clk_rcg2` roots.
- `struct clk_rcg2` instances such as `axi_clk_src`, `mdp_clk_src`, `vcodec0_clk_src`, `csi*_clk_src`, and `mclk*_clk_src` define frequency tables and source selection for functional multimedia clocks.
- `struct clk_branch` instances expose leaf gates for camera (`camss_*`), display (`mdss_*`), video (`venus0_*`), GPU (`oxili_*`), and FD (`fd_*`) consumers.
- `struct gdsc` instances model collapsible power domains for Venus subcores, camera top and sub-blocks, MDSS, GPU CX/GX, and FD. Some domains explicitly declare parent relationships, such as `jpeg_gdsc` and `vfe_gdsc` under `camss_top_gdsc`.
- `struct qcom_cc_desc mmcc_msm8994_desc` aggregates the clock, reset, and GDSC tables for `qcom_cc_map()` and `qcom_cc_really_probe()`.

## Control Flow
The file is mostly declarative: it first defines parent maps, PLLs, frequency tables, root clock generators, branch clocks, GDSCs, and a small reset map. `mmcc_msm8994_probe()` is the active path. It first checks whether the device tree compatible is `qcom,mmcc-msm8992`; if so, it mutates the shared descriptor to remove unsupported JPEG, FD, and Venus core2 resources and swaps several `freq_tbl` pointers to MSM8992-specific rate tables. It then calls `qcom_cc_map()` to obtain a regmap, configures four alpha PLLs (`mmpll0_early`, `mmpll1_early`, `mmpll3_early`, `mmpll5_early`), and finishes with `qcom_cc_really_probe()` to register clocks, resets, and power domains with the kernel clock framework.

## Dependencies
- Linux core/platform infrastructure: `<linux/platform_device.h>`, `<linux/of.h>`, `<linux/module.h>`, `<linux/regmap.h>`, and clock-provider headers.
- Qualcomm clock framework headers: `common.h`, `clk-regmap.h`, `clk-regmap-divider.h`, `clk-alpha-pll.h`, `clk-rcg.h`, `clk-branch.h`, `reset.h`, and `gdsc.h`.
- Device-tree clock IDs from `<dt-bindings/clock/qcom,mmcc-msm8994.h>`.
- Framework entry points include `qcom_cc_map()`, `qcom_cc_really_probe()`, `clk_alpha_pll_configure()`, and `of_device_is_compatible()`.

## Integration Points
- Device tree compatibles `qcom,mmcc-msm8992` and `qcom,mmcc-msm8994` select this driver through `mmcc_msm8994_match_table`.
- Consumers integrate through exported clock IDs in `mmcc_msm8994_clocks`, especially camera, MDSS, Venus, GPU, and FD nodes that request branch clocks and source clocks.
- Power-domain consumers integrate through the `gdsc` array, including nested domain relationships for camera, Venus, and GPU blocks.
- Reset consumers get only one explicit reset line here, `CAMSS_MICRO_BCR`, so most integration is clock and GDSC oriented rather than reset heavy.
- The MSM8992 compatibility path is an internal integration point: the same source file services two SoCs by nulling descriptor entries and replacing frequency tables at probe time.

## Risks
- `mmcc_msm8994_desc` is declared `static const` but its pointer fields are mutated during probe for MSM8992. That pattern works in practice because the arrays are writable objects behind the descriptor, but it creates a hidden global-state dependency and would be unsafe if multiple incompatible instances were ever probed concurrently.
- The MSM8992 path removes clocks and GDSCs by assigning `NULL`; any mismatch between the binding header and the nulling list could leave consumers with missing or stale IDs.
- Only a subset of PLLs is explicitly configured in probe. Correct operation therefore depends on default hardware programming or on consumers not requiring additional PLL setup paths.
- The comment on `P_MMPLL5` notes uncertainty about real hardware use, which is a signal that some source-selection coverage was inferred rather than strongly validated.
- Many branch clocks rely on shared parents and hand-maintained frequency tables; an incorrect table entry can manifest as silent display/camera instability rather than an obvious probe failure.

## Test/Build Signals
- Build-time signal comes from inclusion of `dt-bindings/clock/qcom,mmcc-msm8994.h` and the large designated-index arrays: enum or binding drift would typically fail compilation.
- Successful probe requires `qcom_cc_map()` to succeed and `qcom_cc_really_probe()` to register the descriptor without regmap or registration errors.
- There are no self-tests in the file. Practical validation signals are successful boot-time binding to `qcom,mmcc-msm8992` or `qcom,mmcc-msm8994`, plus working camera, display, Venus, GPU, and FD clients with no clock or GDSC errors in kernel logs.
