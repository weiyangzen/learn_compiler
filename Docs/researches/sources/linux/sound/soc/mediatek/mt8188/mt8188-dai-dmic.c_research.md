# Research: sources/linux/sound/soc/mediatek/mt8188/mt8188-dai-dmic.c

## Purpose
`mt8188-dai-dmic.c` implements the MT8188 digital microphone capture DAI. It configures up to eight DMIC channels through four DMIC blocks, loads IIR coefficient defaults, controls DMIC clocks and FIFO reset sequencing, and exposes hardware gain controls for each DMIC block.

## Important APIs and Data Structures
- `struct mtk_dai_dmic_ctrl_reg` maps each DMIC block to its control register.
- `struct mtk_dai_dmic_hw_gain_ctrl_reg` maps each DMIC block to gain bypass and gain control registers.
- `struct mtk_dai_dmic_priv` caches gain-enable choices, active channel count, and hi-res clock requirement.
- `mtk_dai_dmic_iir_coeff_reg_defaults[]` contains default IIR coefficient writes for all four DMIC blocks.
- `mtk_dai_dmic_hw_params()` validates channels, configures DMIC source array mapping, loads coefficients, selects voice mode by rate, sets phase/IIR/two-wire fields, and caches channel count.
- `mtk_dmic_event()` performs DAPM power sequencing: FIFO reset request, mode/IIR setup, source enable, hi-res and DMIC gate clocks, reset release, and shutdown delay/clock disable.
- `mtk_dmic_gain_event()` toggles per-block gain bypass/on state based on cached controls.
- `mt8188_dai_dmic_register()` registers the DAI, DAPM widgets/routes, controls, and private state.

## Control Flow
Registration creates the `DMIC` capture DAI and allocates one private state block at `MT8188_AFE_IO_DMIC_IN`. On hw_params, the driver maps the requested channel count to the number of DMIC blocks, programs all active blocks, and marks 96 kHz as hi-res. DAPM `DMIC_CK_ON` then performs pre/post power transitions around the DMIC source registers and clocks. DAPM `DMIC_GAIN_ON` enables or bypasses hardware gain for active blocks according to ALSA enum controls.

## Dependencies
The file depends on delay, runtime PM, regmap, ALSA PCM params, MT8188 clock helpers, shared AFE state, and MT8188 register macros. Clock event handling uses `mt8188_afe_enable_clk()` and `mt8188_afe_disable_clk()` with `MT8188_CLK_AUD_AFE_DMIC*` and `MT8188_CLK_AUD_DMIC_HIRES*` handles.

## Integration Points
The platform callback table invokes `mt8188_dai_dmic_register()`. DAPM routes expose `I004` through `I011` as capture injection points and connect `DMIC_INPUT` to `DMIC Capture`. Hardware gain mixer controls are visible to userspace. DMIC clock gates come from `mt8188-audsys-clk.c` and are resolved in `mt8188-afe-clk.c`.

## Risks
- Channels are validated only as `1..8`, but the block mapping groups channels into four two-channel DMIC blocks; odd channel counts still enable the containing block.
- Unsupported rates fall back to 48 kHz register mode with only a debug log, even though the DAI rate mask advertises fixed supported rates.
- Several clock enable calls in DAPM events ignore return values, so partial clock failures can be silent.
- Gain controls are matched by control-name strings, which makes renames behaviorally significant.

## Test and Build Signals
Build coverage requires DMIC register macros and ASoC control support. Runtime checks should include capture at 8, 16, 32, 48, and 96 kHz; channel counts from 1 through 8; toggling `DMIC*_HW_GAIN_EN`; reading current gain registers; and verifying DAPM powers `DMIC_CK_ON`, `DMIC_GAIN_ON`, regular DMIC gates, and hi-res gates only for 96 kHz.
