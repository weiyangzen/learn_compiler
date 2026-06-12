# Research: sources/linux/sound/soc/mediatek/mt8186/mt8186-dai-hw-gain.c

## Purpose
This file registers the MT8186 hardware gain DAIs for two stereo-capable gain blocks. It exposes ALSA mixer volume controls, DAPM widgets/routes for routing audio through the gain engines, and DAI operations that program gain block sample-rate mode and ramp behavior.

## Important APIs/Data Structures
- `mt8186_dai_hw_gain_register()` allocates an `mtk_base_afe_dai`, links it into `afe->sub_dais`, and publishes DAI drivers, controls, widgets, and routes.
- `mtk_dai_gain_driver[]` defines `HW Gain 1` and `HW Gain 2` as playback/capture DAIs with symmetric rate, channels, and sample bits.
- `mtk_hw_gain_controls[]` exposes `HW Gain 1 Volume` and `HW Gain 2 Volume` through `SOC_SINGLE` controls backed by `AFE_GAIN1_CON1` and `AFE_GAIN2_CON1`.
- DAPM mixer controls use `SOC_DAPM_SINGLE_AUTODISABLE` against `AFE_CONN13_1`, `AFE_CONN14_1`, `AFE_CONN15`, and `AFE_CONN16` with input bit IDs from `mt8186-interconnection.h`.

## Control Flow
On registration, the file contributes its DAI definitions and DAPM graph to the shared AFE component. During `hw_params`, `mtk_dai_gain_hw_params()` transforms the PCM rate with `mt8186_rate_transform()`, writes the gain mode field in the selected gain control register, and sets sample-per-step to `0x40` for gain 1 or `0` for gain 2. When DAPM powers a gain supply, `mtk_hw_gain_event()` clears current gain and target gain before enabling, allowing the hardware ramp-up path to start from zero.

## Dependencies
The implementation depends on Linux regmap, ALSA SoC DAPM/control macros, `mt8186-afe-common.h` for AFE structures, DAI IDs, rate transform, and register field names, and `mt8186-interconnection.h` for AFE interconnect input bit positions.

## Integration Points
The DAIs named `HW Gain 1` and `HW Gain 2` are consumed by the MT8186 machine driver backend links in `mt8186-mt6366.c`. Routes connect gain inputs from CONNSYS I2S and ADDA uplink sources and expose endpoints named `HW Gain 1 In Endpoint`, `HW Gain 1 Out Endpoint`, and `HW Gain 2 Out Endpoint` for higher-level graph wiring.

## Risks
The code chooses gain 1 versus gain 2 partly by DAI ID and partly by comparing widget names, so route/widget name drift can program the wrong register. Both gain blocks use `GAIN1_*` masks and shifts in several calls; this appears intentional only if gain1 and gain2 fields are layout-compatible. Unsupported or mis-transformed rates are not rejected locally after `mt8186_rate_transform()`.

## Test/Build Signals
Build coverage should compile this file with `CONFIG_SND_SOC_MT8186` and verify that all register macros resolve through the MT8186 headers. Runtime signals are DAPM route creation, visibility of the two volume controls, successful `hw_params` for supported rates/formats, and regmap writes to `AFE_GAIN*_CON*` during stream startup.
