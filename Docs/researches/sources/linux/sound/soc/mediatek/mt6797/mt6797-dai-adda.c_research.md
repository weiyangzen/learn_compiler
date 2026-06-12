# Research: sources/linux/sound/soc/mediatek/mt6797/mt6797-dai-adda.c

## Purpose
This file registers and configures the MT6797 ADDA DAI, including analog/digital audio playback and capture widgets, DAPM supplies, interconnect mixers, and hw_params programming for downlink and uplink sample-rate paths.

## Important APIs/Data Structures
- Mixer controls `mtk_adda_dl_ch1_mix[]` and `mtk_adda_dl_ch2_mix[]` select DL, ADDA UL, and PCM capture sources into ADDA playback channels.
- `mtk_adda_ul_event()` delays after capture power-down to satisfy minimum 1/fs timing before AFE off.
- `mtk_dai_adda_widgets[]` defines ADDA mixers, ADDA enable supplies, DL/UL supplies, top clock supplies, and `mtkaif_26m_clk`.
- `mtk_dai_adda_routes[]` wires DL memifs into ADDA playback and supplies into playback/capture paths.
- `mtk_dai_adda_hw_params()` programs `AFE_ADDA_*` registers for playback upsampling/gain and capture voice/new-interface modes.
- `mtk_dai_adda_driver[]` exposes a bidirectional `ADDA` DAI.
- `mt6797_dai_adda_register()` appends this DAI, widgets, and routes to `afe->sub_dais`.

## Control Flow
During platform probe, `mt6797_dai_adda_register()` allocates a sub-DAI node and adds ADDA resources to the AFE list. At runtime, DAPM supplies power ADDA blocks and clock gates as routes become active. `hw_params` branches by stream: playback clears predistortion, selects DL source rate/up-sampling/gain, and writes DL source registers; capture selects internal ADC, computes UL voice mode, configures new-interface registers for normal or high-rate capture, and writes UL source control.

## Dependencies
The file depends on MT6797 register and interconnection macros plus common `mtk-dai-adda-common.h` rate-transform helpers. It requires `afe->regmap` and `afe->sub_dais` from the platform probe and DAPM route names from memif and hostless/PCM modules.

## Integration Points
The `ADDA` DAI is used as the primary codec backend in `mt6797-mt6351.c`. Its route names (`ADDA Playback`, `ADDA Capture`, `ADDA_UL_CH*`) are referenced by memif capture routes, PCM routes, and hostless routes.

## Risks
- The capture path contains duplicated `voice_mode = mtk_adda_ul_rate_transform(...)` and later forces `AFE_ADDA_NEWIF_CFG2` to `8 << 28` even after the high-rate branch, which may override intended high-rate configuration.
- Magic register constants for gains and interface configuration are not self-validating.
- The power-down delay is timing-sensitive; removing it can cause audible artifacts or AFE shutdown races.

## Test/Build Signals
Build verifies the ADDA common helper linkage and register macros. Runtime tests should cover 8/16/48/96/192 kHz playback and capture, DAPM power sequencing, MT6351 codec playback/capture, and hostless routes that depend on ADDA capture/playback endpoints.
