# Research: sources/linux/sound/soc/mediatek/mt8189/mt8189-dai-pcm.c

## Purpose

`mt8189-dai-pcm.c` implements the MT8189 PCM interface DAI named `PCM 0`. It provides a bidirectional PCM/I2S-format backend for the SoC audio graph, configures PCM interface registers from ALSA hw_params, defines playback interconnection mixers, and registers the DAI, widgets, and routes with the shared AFE platform.

## Important APIs/Data Structures

- PCM hardware setting enums describe left-channel repeat, VBT 16 kHz mode, modem selection, sync type, Bluetooth TX mode, AFIFO source, clock source, word length, PCM mode, format, BCLK inversion, enable, and 1x clock-domain/slave-mode selectors.
- `pcm_rate_transform()` maps 8/16/32/48 kHz rates to `MTK_AFE_PCM_RATE_*` selectors.
- `pcm_1x_rate_transform()` maps the same rates to PCM 1x enable-mode selectors.
- `mtk_pcm_0_playback_ch1_mix[]`, `mtk_pcm_0_playback_ch2_mix[]`, and `mtk_pcm_0_playback_ch4_mix[]` define possible sources for PCM playback channels.
- `mtk_dai_pcm_widgets[]` defines PCM playback mixers, `PCM_0_EN`, `PCM0_CG`, and external input/output widgets.
- `mtk_dai_pcm_routes[]` connects PCM playback/capture widgets to memifs and external endpoints.
- `mtk_dai_pcm_driver[]` registers `PCM 0` with playback and capture streams, symmetric rate, symmetric sample bits, and `mtk_dai_pcm_ops`.

## Control Flow

`mt8189_dai_pcm_register()` allocates an `mtk_base_afe_dai`, assigns the single DAI driver plus widgets/routes, appends it to `afe->sub_dais`, and returns to the platform probe.

`mtk_dai_pcm_hw_params()` derives the PCM rate selector and 1x rate selector from `params_rate()`, checks whether playback or capture widgets are already active, and returns early if either side is active so the full-duplex shared PCM register settings are not rewritten mid-stream. For `MT8189_DAI_PCM_0`, it builds `pcm_con0` with non-inverted BCLK, no left-channel repeat, VBT disabled, one-BCK sync, AFIFO bypass mode, master clock mode, requested sample rate, and I2S data format. It builds `pcm_con1` with internal modem, dual-mic TX mode, 26 MHz hopping domain, and the 1x rate selector. It then writes those values into `AFE_PCM0_INTF_CON0` and `AFE_PCM0_INTF_CON1`.

## Dependencies

The file depends on Linux regmap, ALSA PCM params, ASoC DAPM/control APIs, and local headers `mt8189-afe-common.h`, `mt8189-interconnection.h`, and `mt8189-afe-clk.h`. It uses register and bitfield macros for the PCM interface from the MT8189 register/common headers.

## Integration Points

The exported `mt8189_dai_pcm_register()` is called by `mt8189-afe-pcm.c` during AFE probe. The machine driver defines a `PCM_0_BE` backend link using CPU DAI `PCM 0`, marks it no-PCM/playback-only, and applies 48 kHz startup constraints through `mt8189_pcm_ops`. DAPM routes connect `PCM 0 Playback` to `AFE_PCM_OUTPUT` and `PCM 0 Capture` to `AFE_PCM_INPUT`, with playback sources from `DL2`, `DL0`, and `DL_24CH`.

## Risks

- The file header says I2S control even though the implementation is PCM DAI control; this is cosmetic but can confuse maintenance.
- `regmap_update_bits()` for `AFE_PCM0_INTF_CON0` uses `~(unsigned int)PCM0_EN_MASK_SFT` as the mask, which appears to mean "all bits except enable" but relies on the `_MASK_SFT` macro representing a shifted mask.
- `hw_params` returns success without reconfiguring if either playback or capture widget is active; mismatched params between active and new stream depend on ASoC symmetric constraints being sufficient.
- Unsupported rates fall back to 48 kHz selectors after warning, rather than hard-failing.
- Only DAI ID `MT8189_DAI_PCM_0` is supported; any future PCM DAI IDs will fail until this switch is extended.

## Test/Build Signals

Build should verify the `PCM 0` DAI compiles and links through the AFE platform registration. Runtime tests should cover `PCM_0_BE` route creation, playback path from `DL2`/`DL0`/`DL_24CH`, capture path from `AFE_PCM_INPUT`, 8/16/32/48 kHz hw_params, full-duplex open behavior with symmetric constraints, and suspend/resume with `PCM0_CG` and `PCM_0_EN` DAPM supplies.
