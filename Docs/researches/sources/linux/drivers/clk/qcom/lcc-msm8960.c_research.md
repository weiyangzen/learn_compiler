# Research: sources/linux/drivers/clk/qcom/lcc-msm8960.c

## Purpose
Implements the LPASS clock controller for MSM8960-family platforms. It exports a richer audio clock tree than the IPQ806x variant, covering MI2S, PCM, SlimBus, and multiple codec/spare I2S interfaces.

## Important APIs/data structures
- `pll4` is the local LPASS PLL feeding nearly all generated clocks.
- Macro families like `CLK_AIF_OSR_SRC`, `CLK_AIF_OSR_CLK`, `CLK_AIF_OSR_DIV_CLK`, and `CLK_AIF_OSR_BIT_CLK` generate repeated interface clock structures for multiple I2S paths.
- Two frequency-plan sets, `_492` and `_393`, support different PLL4 speeds; the probe chooses between them dynamically.
- `lcc_msm8960_clks[]` is the exported clock array.
- `lcc_msm8960_desc` carries regmap and clock metadata for `qcom_cc_really_probe()`.

## Control flow
The file statically creates the full clock tree. `lcc_msm8960_probe()` first patches PXO parent naming to CXO when the compatible is `"qcom,lcc-mdm9615"`. It then maps registers, reads register `0x4` to determine PLL4 speed, switches several `freq_tbl` pointers to the 492 MHz plan when `val == 0x12`, forces PLL4 selection on the LPASS primary mux by writing `0xc4 = 0x1`, and registers the controller with `qcom_cc_really_probe()`.

## Dependencies
- Qualcomm common clock framework for PLLs, RCGs, branches, muxes, and dividers.
- DT binding IDs from `qcom,lcc-msm8960.h`.
- Parent clock naming from DT, with a special `cxo` compatibility path for MDM9615.

## Integration points
- Exposes a large set of LPASS clocks covering MI2S, PCM, SlimBus, codec I2S mic/speaker, and spare I2S mic/speaker interfaces.
- Supports multiple compatibles: MSM8960, APQ8064, and MDM9615.
- Selects rate plans dynamically based on the programmed PLL4 speed instead of hardcoding one table.

## Risks
- The macro-generated declarations reduce repetition but make it easier to miss subtle differences between interfaces.
- Probe mutates shared parent-data and `freq_tbl` pointers before registration; future refactors must preserve the order.
- The special MDM9615 CXO/PXO rename is global mutable state, so assumptions about one probe instance at a time are baked in.

## Test/build signals
- Build success depends on the MSM8960 LPASS binding header and Qualcomm clock helpers.
- Runtime validation includes correct compatibility-based parent naming, correct PLL4-speed plan selection, successful mux write, and successful common probe.
- Functional testing should verify exact audio-related rates because most complexity is in the rate tables.
