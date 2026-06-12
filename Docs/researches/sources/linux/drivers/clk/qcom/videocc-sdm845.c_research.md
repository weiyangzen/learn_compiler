# Research: sources/linux/drivers/clk/qcom/videocc-sdm845.c

## Purpose
This file defines the SDM845 VideoCC block: one PLL, a Venus source clock, multiple bus/debug/video branch clocks, and three GDSCs for Venus and the two vcodec domains.

## Important APIs/Data Structures
- `video_pll0` plus its Fabia-style configuration are the top-rate source.
- `video_cc_venus_clk_src` is the primary `clk_rcg2` rate generator.
- `clk_branch` objects expose APB, AT, QDSS, VCODEC, and VENUS clocks.
- `venus_gdsc`, `vcodec0_gdsc`, and `vcodec1_gdsc` model power domains.
- `video_cc_sdm845_desc` packages the regmap, clock, and GDSC tables for `qcom_cc_really_probe()`.

## Control Flow
Probe maps registers, configures the PLL through `clk_fabia_pll_configure()`, then registers the descriptor with `qcom_cc_really_probe()`. After that, standard CCF operations drive branch gating and source-rate propagation.

## Dependencies
It relies on Qualcomm common clock helpers, alpha PLL support, branch/RCG/regmap clock types, and `dt-bindings/clock/qcom,videocc-sdm845.h`.

## Integration Points
The OF compatible is `qcom,sdm845-videocc`. Downstream multimedia and debug blocks request the published clock IDs. The GDSCs integrate with the Qualcomm power-domain framework used by video hardware.

## Risks
This file mixes debug clocks and functional video clocks, so bad register tables can break both tracing and media paths. Because rates are hard-coded in frequency tables, silicon variant mismatches would surface as unstable or missing operating points.

## Test/Build Signals
Build success requires the DT binding header and Qualcomm clock framework symbols. Runtime validation is a clean probe plus successful enablement of Venus and vcodec clocks without halt-check or power-domain failures.
