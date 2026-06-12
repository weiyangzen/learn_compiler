# Research: sources/linux/drivers/clk/qcom/videocc-sm8250.c

## Purpose
This driver models the SM8250 VideoCC block: two Lucid PLLs, per-engine source/divider clocks, reset lines, and four GDSCs for the MVS0/MVS1 and companion subdomains.

## Important APIs/Data Structures
- `video_pll0` and `video_pll1` are the top programmable sources.
- `clk_rcg2` and `clk_regmap_div` objects build the MVS0/MVS1 source and divided paths.
- Branch clocks expose `video_cc_mvs0_clk`, `video_cc_mvs0c_clk`, `video_cc_mvs1_div2_clk`, and `video_cc_mvs1c_clk`.
- `video_cc_sm8250_resets[]` defines BCR and asynchronous reset entries.
- Four `gdsc` objects represent main and companion power domains.

## Control Flow
Probe enables runtime PM, resumes the block, maps registers, configures both PLLs, explicitly keeps AHB and XO clocks enabled, registers the descriptor via `qcom_cc_really_probe()`, and finally releases the PM runtime reference.

## Dependencies
The file depends on Qualcomm clock framework helpers, runtime PM, reset support, divider clock helpers, and `dt-bindings/clock/qcom,videocc-sm8250.h`.

## Integration Points
The compatible string is `qcom,sm8250-videocc`. Video and CVP drivers consume the clock/reset IDs and GDSCs defined here.

## Risks
This file mixes runtime PM, always-on CBCR programming, and asynchronous reset timing. Any table error can break one video engine while leaving others partially functional, which makes failures harder to diagnose.

## Test/Build Signals
Static confidence comes from successful build and descriptor assembly. Runtime signals are PM resume success, clean PLL programming, proper halt behavior on branches, and working resets/GDSCs for both engines.
