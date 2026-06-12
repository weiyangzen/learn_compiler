# Research: sources/linux/drivers/clk/qcom/videocc-sm8350.c

## Purpose
This file implements VideoCC support for SM8350 and the closely related SC8280XP variant. It defines two PLLs, AHB/MVS/sleep/XO source trees, reset lines, and four GDSCs.

## Important APIs/Data Structures
- `video_pll0` and `video_pll1` use Lucid-family PLL descriptions.
- Source clocks include `video_cc_ahb_clk_src`, `video_cc_mvs0_clk_src`, `video_cc_mvs1_clk_src`, `video_cc_sleep_clk_src`, and `video_cc_xo_clk_src`.
- Divider clocks and branch clocks expose engine and divided outputs.
- `video_cc_sm8350_resets[]` includes BCR and clock-ARES entries.
- `video_cc_sm8350_desc` is the final registration descriptor.

## Control Flow
Probe enables runtime PM, resumes the block, and branches on compatible string. For `qcom,sc8280xp-videocc` it rewrites sleep/XO register offsets, swaps VCO tables, and replaces MVS frequency tables. It then maps the block, configures both PLLs, forces AHB and XO clocks on, registers the descriptor, and releases the PM reference.

## Dependencies
It depends on PM runtime, Qualcomm common clock support, divider helpers, reset/GDSC support, and DT bindings for clocks and resets.

## Integration Points
OF matches both `qcom,sm8350-videocc` and `qcom,sc8280xp-videocc`. Multimedia clients depend on the exported IDs, and variant-specific behavior is selected solely by DT compatible.

## Risks
The mutable global tables make variant handling sensitive to probe order and future reuse assumptions. Incorrect compatible strings would apply the wrong register layout or frequency tables.

## Test/Build Signals
Build-time checks are mainly type/table consistency. Runtime signals are successful variant-specific probe, correct always-on CBCR writes, and functional clocks/resets for both base and SC8280XP layouts.
