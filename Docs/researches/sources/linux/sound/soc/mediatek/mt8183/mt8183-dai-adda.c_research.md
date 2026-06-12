# Research: sources/linux/sound/soc/mediatek/mt8183/mt8183-dai-adda.c

## Purpose
This file implements the MT8183 ADDA DAI, covering analog codec playback/capture paths, MTKAIF capture configuration, DMIC control, DAPM routing, and ADDA hardware parameter programming.

## Important APIs and data structures
`mtk_adda_controls` exposes the `MTKAIF_DMIC` enum control, backed by `afe_priv->mtkaif_dmic`. `mtk_dai_adda_widgets` defines ADDA playback/capture mixers, ADDA enable supplies, playback/capture supplies, and required clock supplies. `mtk_dai_adda_routes` connects DL memifs and ADDA capture/playback pins. `mtk_dai_adda_hw_params()` programs downlink sample-rate/up-sampling/gain fields for playback and MTKAIF/IIR/uplink source fields for capture. `mt8183_dai_adda_register()` contributes this DAI to the AFE sub-DAI list.

## Control flow
Registration allocates a `mtk_base_afe_dai`, adds it to `afe->sub_dais`, and assigns the ADDA DAI driver, controls, widgets, and routes. During DAPM ADDA capture enable, `mtk_adda_ul_event()` switches to DMIC mode when requested and turns on DMIC channels; on power-down it waits at least 125 microseconds. During stream setup, playback clears predistortion, computes the ADDA downlink rate transform, selects up-sampling by rate, enables gain, writes DL source registers, and sets SDM gain. Capture calls `set_mtkaif_rx()` based on protocol/calibration state, selects internal ADC, sets voice mode, enables IIR, writes IIR coefficients, and configures analog mic mode unless DMIC DAPM handling later overrides it.

## Dependencies
The file depends on `mt8183-afe-common.h` for private state and DAI IDs, `mt8183-interconnection.h` for interconnect input numbers, `mt8183-reg.h` for register fields, and `../common/mtk-dai-adda-common.h` for ADDA rate transforms and MTKAIF delay constants. It uses regmap and ASoC DAPM/control APIs.

## Integration points
The AFE core calls `mt8183_dai_adda_register()` through its registration callback list. Machine drivers use the resulting CPU DAI named `ADDA` as the primary codec back end, usually connected to `mt6358-sound`. Memif routes can source/sink `ADDA Playback` and `ADDA Capture`.

## Risks
MTKAIF protocol and calibration fields must be initialized elsewhere before capture for protocol 2 clock-phase handling to be meaningful. The DMIC control updates driver state and DAPM event code writes register fields directly, so mismatches can produce silent capture. Playback magic values for attenuation and up-sampling are hardware-specific and hard-coded.

## Test and build signals
Build signals include resolution of ADDA common helpers and register macros. Runtime signals include visible `ADDA` DAI, `MTKAIF_DMIC` mixer control, working primary codec playback/capture, correct DMIC/AMIC switching, and no capture underruns after the DAPM power-down delay.
