# Research: sources/linux/drivers/clk/qcom/camcc-sc7280.c

## Purpose
This file implements the Qualcomm SC7280 camera clock controller (`CAM_CC`) driver in the Linux common clock framework. It describes the clock tree, PLL programming, branch gates, and camera power domains exposed by the CAM_CC hardware block, then registers that description against the `qcom,sc7280-camcc` device tree compatible so camera consumers can request clocks, resets, and power domains through standard kernel frameworks.

## Important APIs/Data Structures
- `struct clk_alpha_pll`, `struct clk_alpha_pll_postdiv`, and `struct alpha_pll_config` define seven PLLs and their post-dividers. SC7280 mixes Lucid PLLs with one Zonda PLL, and probe explicitly programs them with `clk_lucid_pll_configure()` and `clk_zonda_pll_configure()`.
- `struct parent_map`, `struct clk_parent_data`, `struct freq_tbl`, and `struct clk_rcg2` model root clock generators for camera buses and engines such as BPS, CAMNOC, CCI, ICP, IFE, IFE-lite, IPE, JPEG, LRME, MCLK, sleep, and XO derived paths.
- `struct clk_branch` instances expose the leaf gates. Most use `clk_branch2_ops`, set `CLK_SET_RATE_PARENT`, and select appropriate halt policies such as `BRANCH_HALT` or `BRANCH_HALT_DELAY`.
- `struct gdsc` instances describe the camera power domains: `cam_cc_titan_top_gdsc`, `cam_cc_bps_gdsc`, `cam_cc_ife_{0,1,2}_gdsc`, and `cam_cc_ipe_0_gdsc`. Several child domains are anchored to `cam_cc_titan_top_gdsc`.
- `cam_cc_sc7280_clocks[]` is the exported clock lookup table keyed by `dt-bindings/clock/qcom,camcc-sc7280.h` IDs. `cam_cc_sc7280_gdscs[]` is the matching exported power-domain table.
- `struct qcom_cc_desc cam_cc_sc7280_desc` packages the regmap config, clocks, and GDSCs for the Qualcomm CC helper layer.

## Control Flow
1. Platform matching happens through `cam_cc_sc7280_match_table` with compatible `qcom,sc7280-camcc`.
2. `cam_cc_sc7280_probe()` calls `qcom_cc_map()` to create a regmap over the CAM_CC register block using the local `regmap_config`.
3. Probe programs all PLLs in a fixed sequence with the hard-coded alpha PLL configs.
4. Probe hands the populated descriptor to `qcom_cc_really_probe()`, which registers the clocks and GDSCs with the common clock and power-domain subsystems.
5. After registration, camera drivers can acquire clocks by ID, and power-domain users can sequence Titan top, BPS, IFE, and IPE domains through the generic GDSC support.

## Dependencies
- Linux common clock framework headers and Qualcomm clock helpers: `clk-alpha-pll.h`, `clk-branch.h`, `clk-rcg.h`, `common.h`.
- Qualcomm GDSC and reset support headers, although this SoC variant exports only GDSCs and no reset map from this file.
- Device tree clock IDs from `dt-bindings/clock/qcom,camcc-sc7280.h`.
- Helper callbacks and register layouts supplied by the generic Qualcomm clock code, especially `qcom_cc_map()` and `qcom_cc_really_probe()`.

## Integration Points
- Device tree integration is via the single compatible string and the firmware clock names used in parent data, notably `bi_tcxo` and `sleep_clk`.
- Camera client drivers integrate through the clock IDs in `cam_cc_sc7280_clocks[]`, which cover CAMNOC fabric clocks, CSI PHY timers, IFE pipelines, BPS, IPE, JPEG, LRME, and external sensor MCLK outputs.
- Power-domain consumers integrate through the GDSC array; BPS and IPE domains use `HW_CTRL`, while all child domains inherit from `cam_cc_titan_top_gdsc`.
- The regmap `max_register` of `0xf00c` bounds what the generic Qualcomm CC layer may access during registration and later control operations.

## Risks
- The file is table-driven and large, so index mismatches between the dt-binding IDs and `cam_cc_sc7280_clocks[]` would silently export the wrong clock to consumers.
- Probe assumes all PLL configurations are valid for the hardware revision; there is no per-revision branching or fallback if a PLL programming sequence is unsuitable.
- SC7280 has no reset map in this driver, so any required camera block resets must be handled elsewhere; if the hardware expects local reset exposure, missing entries could block bring-up.
- Several branches propagate rate changes upward with `CLK_SET_RATE_PARENT`, so an incorrect parent map or frequency table can affect shared upstream clocks rather than only the leaf gate.
- Child GDSCs depend on `cam_cc_titan_top_gdsc`; ordering mistakes in consumer usage can manifest as power collapse issues across multiple camera sub-blocks.

## Test/Build Signals
- Successful build requires the Qualcomm clock framework pieces referenced here, the SC7280 CAM_CC dt-binding header, and a kernel configuration that includes the QCOM clock controller support.
- Runtime success signals are straightforward: the platform driver binds to `qcom,sc7280-camcc`, `qcom_cc_map()` succeeds, and `qcom_cc_really_probe()` registers all clocks and GDSCs without error.
- Useful runtime validation would include enabling representative clocks from each domain, checking branch halt behavior, and verifying that Titan top and child GDSCs power cycle correctly during camera pipeline bring-up.
- Since the file is declarative, regression risk is concentrated in clock table edits; build coverage alone will not catch wrong register offsets, wrong parent selections, or wrong frequency tables.
