# Research: sources/linux/sound/soc/mediatek/mt7986/mt7986-dai-etdm.c

## Purpose
This file registers and controls the MT7986 eTDM DAI. It handles eTDM DAPM routing, per-stream clock startup/shutdown, format parsing, hw_params register programming, trigger enable/disable, and sub-DAI registration.

## Important APIs/Data Structures
- eTDM rate enum maps rates to eTDM-specific FS codes.
- `struct mtk_dai_etdm_priv` stores BCLK/LRCK inversion flags, slave/master mode, and serial format.
- `mt7986_etdm_rate_transform()` maps ALSA rates to eTDM FS codes.
- `get_etdm_wlen()` and `get_etdm_ch_fixup()` derive word length and supported channel slot count.
- DAPM widgets/routes connect eTDM playback/capture to `I032/I033` and `I150/I151` interconnect nodes.
- `mtk_dai_etdm_startup()`/`shutdown()` manage bulk clocks and top clock power-down bits.
- `mtk_dai_etdm_config()` writes ETDM_IN5/OUT5 control, relatch, clock source, sample-rate, and divider fields.
- `mtk_dai_etdm_set_fmt()` allocates/stores private format state.
- `mt7986_dai_etdm_register()` appends DAI resources to `afe->sub_dais`.

## Control Flow
At probe, registration adds the eTDM DAI to the platform sub-DAI list. Machine-card BE setup calls `.set_fmt`, which allocates `mtk_dai_etdm_priv` and records I2S/DSP format, inversion, and master/slave flags. Startup enables clocks and ungates ETDM input/output clocks. `hw_params` accepts selected rates, then configures both playback and capture register sets. Trigger start/resume enables both IN5 and OUT5; stop/suspend disables both. Shutdown gates ETDM clocks and disables bulk clocks.

## Dependencies
The file depends on MT7986 AFE private state, MT7986 register macros, regmap, bulk clock data from platform probe, ALSA DAI format masks, and `FIELD_PREP`/bit helpers.

## Integration Points
The MT7986 WM8960 machine card uses the `ETDM` backend DAI with I2S format. Memif widgets in `mt7986-afe-pcm.c` route DL/UL data into and out of eTDM interconnect nodes.

## Risks
- `mtk_dai_etdm_config()` assumes `.set_fmt` ran; `afe_priv->dai_priv[dai->id]` would be NULL otherwise.
- Inversion and slave-mode fields are parsed but not applied to register bits, so requested clock polarity/mastering may be ignored.
- `hw_params` configures both playback and capture sides regardless of substream direction, which may be intentional for symmetric operation but can surprise partial-duplex users.
- Trigger defaults return success for unrecognized commands instead of `-EINVAL`.

## Test/Build Signals
Build catches register-field and DAI-op issues. Runtime tests should cover I2S and DSP formats if supported by boards, all accepted rates, playback-only/capture-only/full-duplex streams, clock polarity expectations on pins, and DAPM route activation.
