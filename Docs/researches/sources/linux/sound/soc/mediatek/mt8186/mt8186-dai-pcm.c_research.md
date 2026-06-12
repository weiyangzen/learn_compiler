# Research: sources/linux/sound/soc/mediatek/mt8186/mt8186-dai-pcm.c

## Purpose
This file implements the MT8186 PCM interface DAI used mainly for Bluetooth SCO-style PCM routing. It defines the PCM DAI, DAPM graph, loopback muxes, format/inversion state, GPIO enable events, and register programming for `PCM_INTF_CON1`.

## Important APIs/Data Structures
- `struct mtk_afe_pcm_priv` stores DAI ID, PCM/I2S/DSP format, BCK inversion, and LRCK inversion.
- `mt8186_dai_pcm_register()` registers the `PCM 1` DAI and initializes private PCM state.
- `mtk_dai_pcm_ops` provides `.hw_params` and `.set_fmt`.
- DAPM widgets include channel mixers `PCM_1_PB_CH1`, `PCM_1_PB_CH2`, supply `PCM_1_EN`, and input/output loopback muxes.

## Control Flow
Registration allocates an AFE sub-DAI, attaches one `PCM 1` DAI, adds widgets/routes, and stores default private state. `set_fmt` maps ALSA DAI format flags to hardware format values (`I2S`, `EIAJ`, `PCM_MODE_A`, `PCM_MODE_B`) and clock inversion bits. `hw_params` exits early if playback or capture widgets are already active, then builds `pcm_con` from modem selection, sync type, BT mode, AFIFO mode, master/slave mode, transformed sample rate, stored format, data width, word length, and inversion bits. The final value is written to `PCM_INTF_CON1` with mask `0xfffffffe`, preserving the enable bit.

## Dependencies
The implementation depends on regmap, ALSA PCM params, `mt8186-afe-common.h` for private storage and register fields, `mt8186-afe-gpio.h` for PCM pin control, and `mt8186-interconnection.h` for input route bits.

## Integration Points
The machine driver backend link named `PCM 1` binds to this DAI and uses the `bt-sco` codec DAI. DAPM routes feed PCM playback from ADDA uplink, DL2, and DL4 sources, and expose loopback paths through I2S0/I2S3 muxes. GPIO enable/disable requests use the `MT8186_DAI_PCM` ID.

## Risks
`hw_params` depends on DAPM playback/capture widget `active` state to avoid reprogramming while either stream is active. Incorrect state can leave stale format or rate bits. The register update mask is broad and manually excludes bit 0; changes to field layout could unintentionally overwrite unrelated bits. Unsupported DAI IDs return `-EINVAL`, but unsupported rates rely on `mt8186_rate_transform()` behavior.

## Test/Build Signals
Build signals are successful compilation with the PCM register and route macros. Runtime signals include `PCM 1` appearing as a backend DAI, GPIO request/release around DAPM power, `PCM_INTF_CON1` programming during `hw_params`, and loopback mux controls changing the PCM/I2S loopback bit.
