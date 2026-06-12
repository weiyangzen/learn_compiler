# Research: sources/linux/drivers/clk/qcom/camcc-sc7180.c

## Purpose
This file implements the Qualcomm SC7180 camera clock controller. It models the camera PLL tree, programmable and branch clocks, exported hardware clock handles, and five Titan-related power domains, then performs a runtime-PM-aware probe sequence that acquires prerequisite parent clocks before registering the camera clock provider.

## Important APIs and Data Structures
- Four PLL providers are declared: three Fabia PLLs (`pll0`, `pll1`, `pll3`) and one Agera PLL (`pll2`). `pll2` additionally exposes `cam_cc_pll2_out_early` as a fixed-factor `clk_hw` and `cam_cc_pll2_out_aux` as a post-divider.
- Parent selection is defined through multiple `parent_map` and `clk_parent_data` arrays, all rooted in the external firmware clock name `"bi_tcxo"` plus internally generated PLL outputs.
- `struct clk_rcg2` plus `freq_tbl` tables define source generators for BPS, two CCI clocks, CPHY RX, four CSI phy timers, fast/slow AHB, ICP, IFE0/1, IFE Lite, IPE0, JPEG, LRME, and five MCLK outputs.
- `struct clk_branch` definitions implement leaf gates and use several halt strategies including `BRANCH_HALT_DELAY`. `cam_cc_slow_ahb_clk_src` carries `CLK_OPS_PARENT_ENABLE`, which signals a dependency on the parent being explicitly enabled while the source is in use.
- `cam_cc_sc7180_hws[]` exports `cam_cc_pll2_out_early` as a raw `clk_hw` in addition to the regmap-backed clocks table. This is the main structural difference from the other files in this work item.
- Five GDSCs are declared: Titan top, BPS, IFE0, IFE1, and IPE0. `bps_gdsc` and `ipe_0_gdsc` use `HW_CTRL`, meaning hardware rather than software owns part of the power-control sequencing.
- `qcom_cc_desc cam_cc_sc7180_desc` bundles regmap config, `clk_hws`, `clks`, and GDSC arrays for the shared registration path.

## Control Flow
- Static declarations build the SC7180 camera clock topology and resource arrays.
- `cam_cc_sc7180_probe()` first enables runtime PM, then creates a PM clock container with `devm_pm_clk_create()`, and explicitly acquires the `"xo"` and `"iface"` clocks via `pm_clk_add()`. Those parent clocks must be present before the controller can safely touch its registers.
- Probe resumes the device with `pm_runtime_resume_and_get()`, maps registers with `qcom_cc_map()`, and programs all four PLLs using `clk_fabia_pll_configure()` or `clk_agera_pll_configure()`.
- The file then calls `qcom_cc_really_probe()` instead of `qcom_cc_probe()`, because the custom runtime-PM and PLL-configuration steps must happen first.
- Runtime PM suspend and resume are wired to `pm_clk_suspend` and `pm_clk_resume` through `cam_cc_pm_ops`.

## Dependencies
- It depends on Linux clock, runtime-PM, and PM clock frameworks via `linux/clk-provider.h`, `linux/pm_clock.h`, and `linux/pm_runtime.h`.
- Qualcomm-specific dependencies come from `clk-alpha-pll.h`, `clk-branch.h`, `clk-rcg.h`, `clk-regmap.h`, `common.h`, `gdsc.h`, and `reset.h`.
- The public binding contract is `<dt-bindings/clock/qcom,camcc-sc7180.h>`.
- The probe sequence assumes DT or firmware provides parent clocks named `"xo"`, `"iface"`, and `"bi_tcxo"` in the expected places.

## Integration Points
- Camera clients consume exported clocks for BPS, ICP, IFE0/1, IFE Lite, IPE0, JPEG, LRME, CAMNOC AXI, CSI PHY timers, and MCLK0..4.
- The `clk_hws` export of `CAM_CC_PLL2_OUT_EARLY` is an integration point for consumers that need the early fixed-factor output directly rather than through a regmap clock index.
- Power integration is more detailed than in Milos or SA8775P because BPS, IFE0/1, and IPE0 each have their own GDSC under Titan top.
- Runtime PM and PM clock integration ensure the camera clock controller only accesses registers while prerequisite parent clocks are active.

## Risks
- The explicit PM clock acquisition makes probe more robust, but also more sensitive to DT naming mismatches. Missing `"xo"` or `"iface"` parents cause immediate probe failure.
- Because the driver exports both `clk_hws` and `clk_regmap` tables, binding/index consistency matters in two parallel namespaces.
- `HW_CTRL` on some GDSCs means software does not have sole control over power sequencing. Debugging failures can require understanding hardware-managed transitions outside this file.
- The manual PLL configuration sequence must stay synchronized with the hardware reset state and with common clock framework expectations; otherwise registration can succeed while rates or lock behavior remain wrong.

## Test/Build Signals
- Build success requires the SC7180 CAM_CC binding header and PM clock/runtime-PM APIs to match the code.
- Probe success depends on acquiring `"xo"` and `"iface"`, resuming the device, mapping registers, configuring PLLs, and successfully completing `qcom_cc_really_probe()`.
- Runtime signals include working suspend/resume through `pm_clk_suspend` and `pm_clk_resume`, usable `pll2_out_early` exports, and stable behavior of hardware-controlled BPS/IPE power domains.
