# Research: sources/linux/sound/soc/mediatek/mt8195/mt8195-dai-pcm.c

## Purpose
- Implements the MT8195 PCM interface DAI named `PCM1`.
- Provides PCMIF DAPM widgets/routes, format negotiation, master/slave clock configuration, sample-rate programming, and registration with the MT8195 AFE.

## Important APIs/Data Structures
- `struct mtk_dai_pcm_rate` maps supported PCMIF rates to PCM mode register values.
- `struct mtk_dai_pcmif_priv` stores slave mode, LRCK inversion, BCK inversion, and selected PCM format.
- `mtk_dai_pcm_rates[]` supports 8, 16, 32, 48, 11.025, 22.05, and 44.1 kHz mappings.
- DAPM widgets include `I002`, `I003`, `O000`, `O001`, `PCM_EN`, `PCM1_INPUT`, `PCM1_OUTPUT`, and clock supplies `aud_asrc11`, `aud_asrc12`, and `aud_pcmif`.
- `mtk_dai_pcm_driver[]` exposes one symmetric-rate/symmetric-sample-bits DAI with 1-2 playback and capture channels and 16/24/32-bit formats.

## Control Flow
- `set_fmt()` validates the DAI ID, stores I2S/DSP_A/DSP_B format selection, LRCK/BCK inversion, and whether the CPU is clock consumer or provider.
- `prepare()` checks playback and capture widget activity; if neither side is active, it calls the hardware configuration routine.
- Configuration maps runtime rate to AFE timing, selects 26 MHz 44.1 kHz or 48 kHz clock domain based on `rate % 8000`, writes PCM mode/format/sync length, selects 16-bit or 24-bit data plus 32/64-BCK word length, and programs master/slave inversion fields.
- `mt8195_dai_pcm_register()` appends the PCMIF sub-DAI, installs DAPM widgets/routes, and allocates private PCMIF state in `afe_priv->dai_priv[MT8195_AFE_IO_PCM]`.

## Dependencies
- Uses `mt8195_afe_fs_timing()` from `mt8195-afe-pcm.c`.
- Depends on MT8195 AFE private data and register macros from `mt8195-afe-common.h` and `mt8195-reg.h`.
- Requires audsys clocks `aud_asrc11`, `aud_asrc12`, and `aud_pcmif` registered by the audsys clock implementation.
- Integrates with ASoC DAI format flags, PCM params, DAPM, and regmap.

## Integration Points
- Registered by the AFE platform driver through `mt8195_dai_pcm_register()`.
- Machine-driver `PCM1_BE` binds to this DAI.
- DAPM routes connect `PCM1 Playback` to `O000`/`O001`, `PCM1 Capture` to `I002`/`I003`, and AFE interconnect inputs `I000`, `I001`, `I070`, and `I071`.

## Risks
- `mtk_dai_pcm_set_fmt()` contains a duplicated declaration of `struct mtk_base_afe *afe`, which is a compile-time source defect.
- Only a subset of AFE rates are in `mtk_dai_pcm_rates[]`; unsupported but externally requested rates fail during prepare.
- Slave mode has a TODO for ASRC settings, so external-clock use may be incomplete.
- `prepare()` skips reconfiguration when either playback or capture widget is already active, which assumes symmetric active streams share compatible parameters.
- Clock-domain selection by `rate % 8000` is concise but depends on all non-8 kHz-family rates being 44.1 kHz-family rates.

## Test/Build Signals
- Compilation should catch the duplicated local variable declaration in `mtk_dai_pcm_set_fmt()`.
- Runtime tests should cover I2S, DSP_A, DSP_B, all inversion combinations, and both CPU master and slave modes.
- PCM1 playback and capture should be tested concurrently because configuration is skipped once either widget is active.
- DAPM tests should confirm ASRC and PCMIF clock supplies resolve and toggle with stream activity.
