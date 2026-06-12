# Research: sources/linux/drivers/clk/qcom/videocc-sm8550.c

## Purpose
This file implements VideoCC for SM8550 while also covering SM8650 and X1E80100 variants. It defines two PLLs, MVS0/MVS1 clocks, optional shift clocks, resets, power domains, and critical-clock metadata.

## Important APIs/Data Structures
- `video_cc_pll0` and `video_cc_pll1` plus mutable `video_cc_pll*_config` structures drive rates.
- `clk_rcg2`, `clk_regmap_div`, and `clk_branch` instances form the engine trees.
- Optional shift clocks exist for newer variants and are inserted into the exported clock array at probe time.
- `video_cc_sm8550_driver_data` provides alpha PLL arrays and critical CBCR lists.
- `video_cc_sm8550_desc` uses RPM-backed probing and reset/GDSC integration.

## Control Flow
Probe checks the DT compatible. `qcom,x1e80100-videocc` changes PLL parameters and frequency tables. `qcom,sm8650-videocc` changes PLL parameters, swaps to SM8650 frequency tables, exposes shift clocks and XO source in the clock array, and updates the critical-CBCR list. Final registration is handled by `qcom_cc_probe()`.

## Dependencies
The file depends on Qualcomm CC core support, RPM-enabled probing, PLL/branch/divider helpers, reset/GDSC support, and the SM8650 VideoCC DT binding header used by this source.

## Integration Points
OF matches `qcom,sm8550-videocc`, `qcom,sm8650-videocc`, and `qcom,x1e80100-videocc`. Consumers see different exported clocks depending on compatible string.

## Risks
This is heavily variant-driven mutable state. Probe-order assumptions, partial variant updates, or DT mismatches could expose missing clocks or wrong critical CBCRs.

## Test/Build Signals
Build signals are successful compilation of the shared and variant-specific tables. Runtime signals are proper variant selection, successful RPM-backed registration, and working shift/XO clocks where those variants expose them.
