# Research: sources/linux/sound/soc/mediatek/mt8365/mt8365-dai-adda.c

## Purpose

This file implements the MT8365 internal ADDA backend DAI. It programs downlink and uplink ADDA registers, coordinates the shared ADDA AFE-on bit, enables or disables internal I2S output for playback, exposes ADDA DAPM controls/widgets/routes, and registers the `INT ADDA` DAI with the platform.

## Important APIs/Data Structures

- `mt8365_dai_set_adda_out()` programs downlink sample rate, voice-data mode for 8/16 kHz, 8x upsampling, channel mute-off bits, degrade gain, downlink gain, and SDM defaults.
- `mt8365_dai_set_adda_in()` programs uplink sample rate and selects the internal ADC path.
- `mt8365_dai_enable_adda_on()` and `mt8365_dai_disable_adda_on()` maintain a file-scope `adda_afe_on_ref_cnt` and update the shared ADDA AFE-on bit.
- `mt8365_dai_set_adda_out_enable()` toggles downlink source enable and shared ADDA-on state.
- `mt8365_dai_set_adda_in_enable()` toggles uplink source enable, audio pad FIFO state, delay requirements, and shared ADDA-on state.
- `mt8365_afe_int_adda_ops` implements startup, shutdown, and prepare for the backend DAI.
- `mtk_dai_adda_driver[]`, `mtk_dai_adda_widgets[]`, and `mtk_dai_adda_routes[]` define the ALSA DAI, DAPM widgets, and routing.

## Control Flow

Startup enables the main AFE clock and then enables DAC/DAC pre-distortion top gates for playback or ADC top gate for capture. Prepare is idempotent per stream using `be->prepared[]`; playback configures ADDA downlink, configures I2S output using shared MT8365 helpers, then enables ADDA output and I2S output. Capture configures ADDA uplink and enables the input path. Shutdown checks prepared state, disables the active playback or capture path, clears the prepared flag, disables stream-specific top gates, and disables the main AFE clock.

Registration allocates a `mtk_base_afe_dai`, links it into `afe->sub_dais`, and attaches DAI driver, DAPM widget, and route arrays.

## Dependencies

The file depends on MT8365 clock/common headers, common MediaTek ADDA rate-transform helpers, regmap, Linux bit operations, ALSA PCM params, and the common AFE DAI list structure. It calls I2S output helpers declared in the shared MT8365 header.

## Integration Points

- The platform probe calls `mt8365_dai_adda_register()` through the sub-DAI callback list.
- DMIC code uses `mt8365_dai_enable_adda_on()` and `mt8365_dai_disable_adda_on()` because DMIC clocking shares ADDA infrastructure.
- DAPM routes connect `INT ADDA Playback` to output nodes `O03`/`O04` and ADDA DL mixers, and connect `AIN Mux` internal ADC selection to `INT ADDA Capture`.
- Playback depends on MT8365 I2S output helpers to drive the internal codec path.

## Risks

- `adda_afe_on_ref_cnt` is file-scope rather than per-device, which is risky if multiple MT8365 AFE instances could exist.
- The disable path writes `~AFE_ADDA_UL_DL_ADDA_AFE_ON` as a value under a single-bit mask; this works as zero for the masked bit but is easy to misread.
- Prepare marks streams as prepared only after multiple register writes; partial failures before that point can leave some registers changed.
- Playback supports only S16_LE in the DAI declaration, while capture supports S16_LE and S32_LE; machine routes must respect those advertised formats.

## Test/Build Signals

- Build confirms exported ADDA-on helpers are available to DMIC and that the DAI registration callback links into the platform object.
- Runtime playback tests should cover 8 kHz, 16 kHz, and non-voice rates because downlink voice-data mode changes only for 8/16 kHz.
- Runtime capture tests should cover 16, 32, and 48 kHz with S16/S32 formats.
- Concurrent ADDA and DMIC capture tests are important to validate shared ADDA-on reference counting.
