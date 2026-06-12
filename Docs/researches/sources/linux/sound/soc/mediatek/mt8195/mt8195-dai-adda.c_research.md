# Research: sources/linux/sound/soc/mediatek/mt8195/mt8195-dai-adda.c

## Purpose
- Implements MT8195 ADDA DAIs for analog playback (`DL_SRC`) and capture (`UL_SRC1`, `UL_SRC2`/ADDA6).
- Handles ADDA DAPM routing, MTKAIF protocol/delay setup, digital/analog mic selection, hi-res clock routing, gain control, and rate programming.

## Important APIs/Data Structures
- `struct mtk_dai_adda_priv` tracks whether a DAI currently requires hi-res clocking.
- `mt8195_adda_mtkaif_init()` configures MTKAIF protocol 2, clock inversion, pad protocol bits, and per-MISO delay compensation using calibration results stored in `afe_priv->mtkaif_params`.
- DAPM widgets include ADDA enable supplies, playback/capture supplies, ADDA6 capture supply, `AUDIO_HIRES`, `ADDA_MTKAIF_CFG`, `DL_GAIN_MUX`, `DL_GAIN`, ADDA input/output endpoints, and audsys clock supplies.
- DAPM routes connect ADDA/ADDA6 capture to MTKAIF config, ADC clocks, optional hi-res clocks, mixer inputs, playback gain routing, and output pins.
- Mixer controls route AFE inputs into ADDA playback through `O176`/`O177`; user controls expose `ADDA_DL_Gain`, `MTKAIF_DMIC`, and `MTKAIF_ADDA6_ONLY`.
- `mtk_dai_adda_driver[]` publishes `DL_SRC`, `UL_SRC1`, and `UL_SRC2`.

## Control Flow
- DAPM `ADDA_MTKAIF_CFG` pre-power-up calls `mt8195_adda_mtkaif_init()` so protocol and calibrated delay are programmed before capture paths run.
- ADDA/ADDA6 capture pre-power-up applies DMIC mode; ADDA6 also controls whether MTKAIF sync word 2 is disabled for ADDA6-only operation.
- Playback/capture post-power-down waits about 125 microseconds before AFE shutdown to satisfy a minimum 1/sample-rate delay at 8 kHz.
- `AUDIO_HIRES` switches `MT8195_CLK_TOP_AUDIO_H_SEL` to APLL1 on power-up and back to the 26 MHz crystal on power-down.
- `mtk_afe_adda_hires_connect()` conditionally enables hi-res DAPM routes based on the per-DAI `hires_required` flag.
- `mtk_dai_adda_hw_params()` validates the DAI ID, marks hi-res as required above 48 kHz, and dispatches playback to `mtk_dai_da_configure()` or capture to `mtk_dai_ad_configure()`.
- Playback configuration sets DL sample-rate transform, disables saturation, unmutes both channels, enables voice mode for 8/16 kHz, and selects the newer second SDM path.
- Capture configuration writes UL voice-mode transforms to the ADDA or ADDA6 UL source register.
- `mt8195_dai_adda_register()` appends this DAI group to `afe->sub_dais` and initializes private data for the three ADDA DAI IDs.

## Dependencies
- Uses MT8195 clock helpers, private AFE data, and register definitions from `mt8195-afe-clk.h`, `mt8195-afe-common.h`, and `mt8195-reg.h`.
- Uses common ADDA rate-transform helpers from `../common/mtk-dai-adda-common.h`.
- Depends on audsys clock names registered by `mt8195-audsys-clk.c`, including `aud_dac`, `aud_adc`, `aud_adda6_adc`, and their hi-res variants.
- Consumes MTKAIF calibration state produced by the machine driver and stored in `afe_priv->mtkaif_params`.

## Integration Points
- Registered by `mt8195-afe-pcm.c` through `mt8195_dai_adda_register()`.
- Machine-driver links `DL_SRC_BE`, `UL_SRC1_BE`, and `UL_SRC2_BE` bind to these DAIs.
- The MT6359 machine-driver calibration path feeds the MTKAIF delay values used here.
- DAPM routes integrate with global AFE interconnect widgets such as `I000`, `I001`, `I020`, `I021`, `I070`, and `I071`.

## Risks
- MTKAIF delay programming is skipped when calibration fails, but the path still powers up; audio capture may work poorly without a hard failure.
- Hi-res DAPM routing depends on `hw_params()` setting `hires_required` before DAPM evaluates the route.
- `mtk_audio_hires_event()` contains a duplicated assignment to the 26 MHz parent in the power-down case; it is harmless but signals copy/paste fragility.
- DMIC and ADDA6-only controls mutate shared `mtkaif_params` state and take effect on later DAPM events, not necessarily immediately on active paths.
- Gain control writes raw 16-bit-like values directly to the DL gain field; user-space range validation depends on the ALSA control definition.

## Test/Build Signals
- Build success requires common ADDA helpers and all ADDA register macros to match this source.
- Playback tests should cover 8 kHz, 16 kHz, 48 kHz, 96 kHz, and 192 kHz to verify voice-mode, normal, and hi-res branches.
- Capture tests should cover ADDA and ADDA6, analog mic versus DMIC, and ADDA6-only mode.
- Integration tests should verify MTKAIF calibration data is present before ADDA capture and that DAPM clock supplies resolve by name.
