# Research: sources/linux/drivers/clk/qcom/videocc-sc7280.c

## Purpose
This file implements the Qualcomm Video Clock Controller driver for SC7280. It describes the video clock tree, two video power domains, and the device-tree match/probe path that registers the block with the common Qualcomm clock controller framework.

## Important APIs/Data Structures
- `struct clk_alpha_pll video_pll0` is the main programmable PLL.
- `struct clk_rcg2` instances model source selectors for IRIS and sleep clocks.
- `struct clk_branch` instances expose consumer-facing gates such as `video_cc_mvs0_core_clk` and `video_cc_venus_ahb_clk`.
- `struct gdsc` instances `mvs0_gdsc` and `mvsc_gdsc` describe power domains.
- `struct qcom_cc_desc video_cc_sc7280_desc` aggregates clocks, GDSCs, and regmap settings.
- Core helpers are `qcom_cc_map()`, `clk_lucid_pll_configure()`, and `qcom_cc_really_probe()`.

## Control Flow
Probe maps the MMIO block through `qcom_cc_map()`, programs `video_pll0`, and hands the assembled descriptor to `qcom_cc_really_probe()`. After registration, the common clock framework owns rate selection and branch enable/disable operations for the declared clock nodes.

## Dependencies
The driver depends on Qualcomm clock framework internals from `common.h`, `clk-alpha-pll.h`, `clk-branch.h`, `clk-rcg.h`, `gdsc.h`, and `reset.h`, plus DT IDs from `dt-bindings/clock/qcom,videocc-sc7280.h`.

## Integration Points
The DT entry is `qcom,sc7280-videocc`. Consumers bind to exported clock IDs from the DT bindings. Power-domain consumers depend on the registered GDSCs. The driver is a `module_platform_driver`.

## Risks
The file is table-driven, so errors are most likely bad register offsets, incorrect parent selection, or mismatched DT clock IDs. There is no runtime PM wrapper here, so probe assumes the block is accessible when mapped.

## Test/Build Signals
Build coverage comes from successful compilation against Qualcomm clock headers and DT bindings. Runtime signals are successful platform-driver probe, correct PLL programming, and functional video clients that can enable the declared clocks and GDSCs.
