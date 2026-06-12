# Research: sources/linux/sound/soc/mediatek/mt8186/mt8186-dai-tdm.c

## Purpose
This file implements the MT8186 TDM input DAI. It handles TDM capture registration, low-jitter control, MCLK/APLL routing, GPIO pin activation, DAPM dummy routing, and ETDM input register programming for I2S, left/right-justified, and DSP-style TDM modes.

## Important APIs/Data Structures
- `struct mtk_afe_tdm_priv` stores TDM ID, sample rate, inversion flags, LRCK width, MCLK metadata, TDM format, data mode, slave/master mode, and low-jitter state.
- `mt8186_dai_tdm_register()` registers the `TDM IN` capture DAI and associated controls/widgets/routes.
- `mtk_dai_tdm_ops` provides `.hw_params`, `.set_sysclk`, `.set_fmt`, and `.set_tdm_slot`.
- Helper functions compute LRCK width, normalized channel counts, MCLK validity, and DAPM supply predicates for low-jitter, MCLK, and APLL routes.

## Control Flow
Registration initializes private state with MCLK multiple `512`, MCLK ID `MT8186_TDM_MCK`, and DAI ID `MT8186_DAI_TDM_IN`. `set_fmt` maps ALSA DAI format and clock-provider flags to hardware TDM mode, one-pin/multi-pin data mode, inversion bits, and slave mode. `set_sysclk` validates an explicit MCLK against the chosen APLL. If no MCLK is configured before `hw_params`, the driver derives it as `rate * mclk_multiple`.

`hw_params` computes bit width, LRCK width, effective TDM channels, transformed rate, and relatch rate, then updates `ETDM_IN1_CON0`, `CON1`, `CON2`, `CON3`, `CON4`, and `CON8`. Slave mode enables AFIFO and uses relatch-rate settings. DAPM events request/release TDM GPIO pins and enable/disable the selected MCLK.

## Dependencies
The file depends on regmap, ALSA PCM params, `mt8186-afe-clk.h` for APLL/MCLK helpers, `mt8186-afe-gpio.h` for pin control, `mt8186-afe-common.h` for private AFE state and transforms, and `mt8186-interconnection.h` indirectly as part of the MT8186 DAI family.

## Integration Points
The machine driver backend link named `TDM IN` binds to this DAI. DAPM routes connect `TDM IN` to clock supply `aud_tdm_clk`, enable, optional low-jitter APLL, optional MCLK APLL, and a dummy input mux for codec-less activation.

## Risks
`get_tdm_id_by_name()` always returns `MT8186_DAI_TDM_IN`, which is fine for one TDM DAI but fragile if more TDM widgets are added. `set_tdm_slot` stores `lrck_width`, but `hw_params` recomputes LRCK width from format/mode and does not use the stored value. `get_tdm_lrck_width()` returns zero for DSP modes, yet `hw_params` writes `(lrck_width - 1)`, producing an unsigned all-ones value masked into the register field. MCLK calculation errors are logged but the return from `mtk_dai_tdm_cal_mclk()` inside `hw_params` is not checked.

## Test/Build Signals
Build signals are successful resolution of ETDM register macros and clock helpers. Runtime checks should cover capture startup for 2/4/8 channels, master and slave modes, explicit and derived MCLK, low-jitter mux routing, and DAPM GPIO/MCLK transitions.
