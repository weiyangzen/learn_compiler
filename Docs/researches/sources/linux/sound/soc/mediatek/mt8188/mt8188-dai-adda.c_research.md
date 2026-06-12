# Research: sources/linux/sound/soc/mediatek/mt8188/mt8188-dai-adda.c

## Purpose
`mt8188-dai-adda.c` implements the MT8188 analog/digital ADDA DAI pair: `DL_SRC` playback and `UL_SRC` capture. It configures ADDA sample-rate modes, MTKAIF protocol/delay setup, optional DMIC capture mode, hi-res clock routing, DAPM widgets/routes, and user controls for DL gain and MTKAIF DMIC selection.

## Important APIs and Data Structures
- `struct mtk_dai_adda_priv` stores whether the current stream requires hi-res DAC/ADC clocks.
- `mt8188_adda_mtkaif_init()` programs MTKAIF protocol 2, clock inversion, pad protocol bits, and calibrated MISO delay selection from `mtkaif_param`.
- DAPM event handlers `mtk_adda_mtkaif_cfg_event()`, `mtk_adda_dl_event()`, and `mtk_adda_ul_event()` initialize MTKAIF and apply shutdown delays/mic type.
- `mtk_afe_adda_hires_connect()` conditionally connects `aud_dac_hires` or `aud_adc_hires` supplies based on `hires_required`.
- `mtk_dai_da_configure()` and `mtk_dai_ad_configure()` write playback/capture sample-rate fields and related ADDA settings.
- `mtk_dai_adda_driver[]` defines `DL_SRC` playback and `UL_SRC` capture DAI capabilities.
- `mt8188_dai_adda_register()` contributes DAI drivers, widgets, routes, and controls to `afe->sub_dais`.

## Control Flow
Registration allocates a sub-DAI container, attaches the static DAI/widget/route/control tables, and allocates private state for `DL_SRC` and `UL_SRC`. At hw_params, the DAI marks hi-res mode for rates above 48 kHz and programs either DL or UL ADDA rate registers. DAPM powers ADDA through supplies: playback/capture enable bits, the shared ADDA AFE-on bit, MTKAIF setup before capture power-up, and optional hi-res clock supplies. Shutdown paths delay at least one 8 kHz frame before AFE off.

## Dependencies
This file depends on regmap, bitfield helpers, delay APIs, ALSA SoC DAPM/control APIs, `mt8188-afe-clk.h`, `mt8188-afe-common.h`, `mt8188-reg.h`, and the common MediaTek ADDA rate transform helpers in `../common/mtk-dai-adda-common.h`. It uses `mt8188_afe_private::mtkaif_params` for calibration and DMIC mode.

## Integration Points
The AFE platform probe calls `mt8188_dai_adda_register()` through the DAI callback table. DAPM routes connect ADDA output mixers (`O176`, `O177`) to internal AFE inputs and expose `ADDA_INPUT`/`ADDA_OUTPUT` endpoints for machine routing. Clock supplies rely on audsys clock registration. MTKAIF calibration state is shared with codec/platform setup outside this file.

## Risks
- MTKAIF calibration failure is logged but not fatal, so capture can proceed with default delay settings.
- `get_adda_priv_by_name()` depends on substring matching of clock supply names, which is fragile under route/name changes.
- Hi-res clock selection is cached per DAI at hw_params; unusual DAPM sequencing before hw_params could leave `hires_required` at its default.
- ADDA DMIC mode is a global MTKAIF flag, so concurrent analog/digital capture assumptions must be coordinated by routing.

## Test and Build Signals
Build requires the common ADDA helper and MT8188 register definitions. Runtime signals include successful component registration, ALSA controls `ADDA_DL_GAIN` and `MTKAIF_DMIC Switch`, playback/capture at 8/16/48/96/192 kHz, DAPM activation of `aud_dac_hires`/`aud_adc_hires` above 48 kHz, and MTKAIF calibration logs during capture startup.
