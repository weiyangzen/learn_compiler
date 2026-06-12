# Research: sources/linux/sound/soc/mediatek/mt8188/mt8188-dai-pcm.c

## Purpose
`mt8188-dai-pcm.c` implements the external PCM1 interface DAI for MT8188. It supports playback and capture over a two-channel PCM/I2S-like interface, configures PCM timing/format/master-slave mode, and registers DAPM routing between internal AFE pins and the PCM1 endpoint.

## Important APIs and Data Structures
- `struct mtk_dai_pcm_rate` maps supported sample rates to `PCM_INTF_CON1` mode values.
- `struct mtk_dai_pcmif_priv` caches slave mode, LRCK inversion, BCK inversion, and PCM format selected by `set_fmt`.
- `mtk_dai_pcm_mode()` translates rates into register modes.
- `mtk_dai_pcm_configure()` writes sync frequency, clock domain, PCM mode, format, sync length, bit width, word length, master/slave mode, and clock inversion fields.
- `mtk_dai_pcm_prepare()` configures PCM1 only when both playback and capture widgets are inactive.
- `mtk_dai_pcm_set_fmt()` maps ALSA DAI format, inversion, and clock-provider flags into cached private fields.
- `mt8188_dai_pcm_register()` registers the `PCM1` DAI, widgets, routes, and private state.

## Control Flow
Registration allocates a sub-DAI and a `MT8188_AFE_IO_PCM` private state block. Machine-driver `set_fmt` calls populate format and clock polarity/provider state. At prepare time, if the DAI is not already active in either direction, the driver computes timing from runtime rate and symmetric sample bits, selects a 26 MHz 48 kHz-family or 44.1 kHz-family clock domain, and writes `PCM_INTF_CON1/2`. DAPM routes enable `PCM_1_EN`, ASRC clocks, and `aud_pcmif` for playback/capture paths.

## Dependencies
The file depends on bitfield/regmap helpers, ALSA PCM params and DAI format flags, shared MT8188 AFE ids/state, clock ids for DAPM supplies, and `mt8188_afe_fs_timing()` from the platform file. Register fields come from `mt8188-reg.h`.

## Integration Points
The AFE platform callback table calls `mt8188_dai_pcm_register()`. DAPM connects internal AFE inputs `I002/I003` for capture and outputs `O000/O001` for playback, with selectable sources from `I000/I001/I070/I071`. The PCM interface shares `aud_asrc11`, `aud_asrc12`, and `aud_pcmif` gates registered by audsys clock code.

## Risks
- Slave mode has a TODO for ASRC settings, so externally clocked PCM operation may be incomplete.
- `prepare` skips reconfiguration while either direction is active, relying on symmetric rate/sample-bit constraints to avoid conflicting full-duplex settings.
- Unsupported PCM rates return `-EINVAL`; the advertised rate mask covers only 8 kHz through 48 kHz but the explicit rate table includes common 44.1 kHz-family values.
- The code uses `dai->symmetric_sample_bits` as the bit width source, so machine-driver constraints must keep sample width coherent.

## Test and Build Signals
Compile validation requires PCM register macros and ASoC DAI format flags. Runtime validation should exercise `set_fmt` combinations for I2S, DSP_A, DSP_B, clock inversion modes, master/slave provider modes, and playback/capture at 8, 16, 32, 44.1, and 48 kHz. DAPM debug should show `PCM_1_EN`, `aud_asrc11`, `aud_asrc12`, and `aud_pcmif` transitions.
