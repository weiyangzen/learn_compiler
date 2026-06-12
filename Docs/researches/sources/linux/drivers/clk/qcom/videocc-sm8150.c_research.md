# Research: sources/linux/drivers/clk/qcom/videocc-sm8150.c

## Purpose
This file implements the SM8150 video clock controller with one Trion PLL, one IRIS source clock, video branch clocks, reset lines, and three GDSCs for Venus and the two codec slices.

## Important APIs/Data Structures
- `video_pll0` and `video_pll0_config` establish the root frequency plan.
- `video_cc_iris_clk_src` is the main rate generator.
- Branch clocks export IRIS AHB plus MVS0, MVS1, and MVSC core clocks.
- `video_cc_sm8150_resets[]` exposes block reset controls.
- `venus_gdsc`, `vcodec0_gdsc`, and `vcodec1_gdsc` capture power-domain topology.
- `video_cc_sm8150_desc` is the central descriptor consumed by the Qualcomm CC framework.

## Control Flow
Probe enables runtime PM, resumes the device, maps the register block, programs the Trion PLL, forces the XO CBCR on with `regmap_update_bits()`, registers the clocks/GDSCs/resets through `qcom_cc_really_probe()`, and then drops the runtime PM reference.

## Dependencies
It depends on PM runtime support, Qualcomm clock helpers, GDSC/reset support, and `dt-bindings/clock/qcom,videocc-sm8150.h`.

## Integration Points
The DT compatible is `qcom,sm8150-videocc`. Reset consumers can target the exposed reset IDs, while video hardware drivers consume the clocks and power domains.

## Risks
Runtime PM is mandatory here; probe failure to resume the device blocks register access. The explicit always-on XO write and reset-map offsets are easy places for integration mistakes across revisions.

## Test/Build Signals
Compilation checks descriptor wiring and reset-table definitions. Runtime signals include clean PM resume, successful PLL programming, and working reset, clock, and power-domain control for video clients.
