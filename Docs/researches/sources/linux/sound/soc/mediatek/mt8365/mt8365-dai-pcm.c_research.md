# Research: sources/linux/sound/soc/mediatek/mt8365/mt8365-dai-pcm.c

## Purpose
This file implements the MT8365 `PCM1` ASoC backend DAI. It programs `PCM_INTF_CON1`, supports playback and capture in paired symmetric configurations, exposes DAPM endpoints for PCM1, and registers the DAI with the MTK AFE sub-DAI list.

## Important APIs and Data Structures
`struct mt8365_pcm_intf_data` stores DAI format state: slave/master mode, LRCK inversion, BCLK inversion, and the MT8365 PCM format value. The important functions are `mt8365_dai_pcm_register()`, `init_pcmif_priv_data()`, `mt8365_dai_pcm1_set_fmt()`, `mt8365_dai_pcm1_startup()`, `mt8365_dai_pcm1_prepare()`, `mt8365_dai_pcm1_shutdown()`, and `mt8365_dai_configure_pcm1()`.

The DAI driver advertises `PCM1` with 1-2 channels, 8/16/32/48 kHz rates, `S16_LE` and `S32_LE` formats, plus symmetric rate and sample-bit constraints.

## Control Flow
Registration allocates an `mtk_base_afe_dai`, links it to `afe->sub_dais`, attaches one `PCM1` DAI driver, and installs PCM1 DAPM widgets/routes. `init_pcmif_priv_data()` allocates the per-DAI format state and stores it in `afe_priv->dai_priv[MT8365_AFE_IO_PCM1]`.

`set_fmt` accepts only `SND_SOC_DAIFMT_I2S` at the ASoC API level, records bit-clock/frame inversion, and selects clock provider mode: `CBP_CFP` means external/slave mode, `CBC_CFC` means internal/master mode. Startup enables the main AFE clock only when the DAI was previously inactive. Prepare avoids reprogramming while both playback and capture are active, builds the `PCM_INTF_CON1` configuration from mode, inversion, sync length, sample rate, and word width, then enables the PCM interface. Shutdown disables the interface and main clock only after the last active stream closes.

## Dependencies
The file depends on Linux regmap/bitops helpers, ASoC DAI APIs, PCM parameter helpers, MT8365 clock/common headers, and register macros such as `PCM_INTF_CON1_*` and `MT8365_PCM_FORMAT_*`.

## Integration Points
Machine drivers use the `PCM1` CPU DAI name. DAPM routes connect playback from `O07/O08` to `PCM1 Out` and capture from `PCM1 In` to `I09/I22`. The DAI participates in the same MTK AFE sub-DAI registration path as I2S, ADDA, DMIC, and memory-interface DAIs.

## Risks
Slave mode contains a TODO for ASRC settings, so external-clock capture/playback may need additional hardware programming. `mt8365_dai_configure_pcm1()` uses `dai->symmetric_sample_bits`; correctness depends on ASoC constraints resolving that field as expected. Only four sample rates are accepted at register-programming time, even though future DAI format changes could accidentally advertise more. The ASoC format named I2S maps to an MT8365 PCM-interface format, which can be confusing when integrating with codecs.

## Test and Build Signals
Build signals are successful compilation with the MT8365 AFE common definitions. Runtime signals include `PCM1` appearing as a DAI, rejected unsupported DAI formats/rates, correct master/slave and inversion bits in `PCM_INTF_CON1`, symmetric duplex operation not reprogramming the shared interface midstream, and clean clock disable after the last PCM1 stream shuts down.
