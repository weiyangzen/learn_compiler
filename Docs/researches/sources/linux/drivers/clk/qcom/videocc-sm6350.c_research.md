# Research: sources/linux/drivers/clk/qcom/videocc-sm6350.c

## Purpose
This driver describes the SM6350 video clock controller, including a Fabia PLL with post-divider output, IRIS/sleep clock sources, functional bus/core branches, and MVSC/MVS0 power domains.

## Important APIs/Data Structures
- `video_pll0` and `video_pll0_out_even` provide the programmable root clocks.
- `video_cc_iris_clk_src` and `video_cc_sleep_clk_src` are the main `clk_rcg2` selectors.
- Branch clocks cover IRIS AHB, MVS0 AXI/core, MVSC core/control AXI, sleep, and Venus AHB.
- `mvsc_gdsc` and `mvs0_gdsc` define the power islands.
- `video_cc_sm6350_desc` feeds `qcom_cc_really_probe()`.

## Control Flow
Probe maps the block, configures the Fabia PLL, forces one CBCR on with `qcom_branch_set_clk_en()` for the XO clock path, and registers the descriptor. Normal clock operations are then delegated to the Qualcomm common clock framework.

## Dependencies
It depends on Qualcomm clock controller support, PLL/branch/RCG/GDSC helpers, and `dt-bindings/clock/qcom,sm6350-videocc.h`.

## Integration Points
The compatible string is `qcom,sm6350-videocc`. Video clients consume IDs from the DT binding header. Always-on XO handling is an integration detail for subsystems that assume the reference clock never drops.

## Risks
The explicit always-on write is board-sensitive: a wrong offset would pin or disturb an unrelated clock. Post-divider and parent-table mistakes would directly affect supported media frequencies.

## Test/Build Signals
Static signals are successful compilation and descriptor assembly. Runtime signals are probe success, persistent XO clock availability, and stable enable/rate behavior for IRIS, MVS0, and MVSC consumers.
