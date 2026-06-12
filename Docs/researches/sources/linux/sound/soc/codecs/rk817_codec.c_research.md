# Research: sources/linux/sound/soc/codecs/rk817_codec.c

## Purpose
`rk817_codec.c` implements the ASoC codec driver for the audio block inside the Rockchip RK817 PMIC/MFD. It attaches to the parent RK808/RK817 regmap, enables the PMIC codec clock, registers an ASoC component and DAI, defines capture/playback controls and DAPM routes, and programs I2S format, sample width, digital mute, PLL defaults, and optional differential microphone input.

## Important APIs/Data Structures
`struct rk817_codec_priv` stores the component pointer, parent `struct rk808`, `mclk`, remembered `stereo_sysclk`, and the `mic_in_differential` flag. `rk817_volume_controls` exposes playback volume, capture volume, and mic gain TLV controls. `rk817_dapm_widgets` and `rk817_dapm_routes` model common supplies, ADCs, DACs, class-D speaker path, headphone path, MICL/MICR inputs, HPOL/HPOR/SPKO outputs, and a virtual playback mux choosing HP or SPK. `rk817_dai_ops` implements `.hw_params`, `.set_fmt`, `.set_sysclk`, and `.mute_stream`.

## Control Flow
Platform probe allocates state, stores the parent RK808 pointer, parses the `codec` child node for `rockchip,mic-in-differential`, gets and enables parent `mclk`, then registers the component and DAI. Component probe initializes the component regmap from the parent MFD regmap, writes a digital-top soft reset value, calls `rk817_init()` for vendor-derived defaults and optional mic differential mode, and calls `snd_soc_component_set_pll()` so simple-audio-card users have an initialized PLL path.

Runtime DAI format setup only selects codec master or slave mode in `RK817_CODEC_DI2S_CKM`; it does not inspect serial data format bits. `hw_params` programs both RX and TX width registers for S16 or 24-bit operation, treating S24 and S32 as 24-bit hardware width. `rk817_digital_mute()` toggles DAC mute bits. The DAPM graph turns on the appropriate common, capture, headphone, or speaker supplies when routes to MICL/MICR, HPOL/HPOR, or SPKO become active. Platform remove disables `mclk`.

## Dependencies
The driver depends on the RK808/RK817 MFD parent, shared parent regmap, PMIC codec register definitions from `<linux/mfd/rk808.h>`, clock APIs, OF child-node parsing, platform devices, and ALSA SoC controls, DAPM, DAI, TLV, and PCM params APIs.

## Integration Points
It registers as platform driver `rk817-codec` with module alias `platform:rk817-codec`; it is normally instantiated by the RK808/RK817 MFD core. Machine drivers bind to DAI `rk817-hifi`, which supports 2-8 channel playback and 1-2 channel capture at 8/16/32/44.1/48/96 kHz. Device tree integration is through the parent node's `codec` child and optional `rockchip,mic-in-differential` property, plus a parent `mclk` clock.

## Risks
`rk817_codec_parse_dt_property()` calls `of_property_read_bool()` even if the `codec` child node was not found, so a missing child node should be checked for NULL-safety. The PLL setup is hard-coded with undocumented values and ignores input/output frequencies. `set_sysclk()` only stores the frequency and no later path validates it. `set_fmt()` handles only master/slave clocking, not I2S/left/right/DSP data formats. Probe returns `-ENXIO` for missing `mclk` after only a debug log, which can make board bring-up less obvious.

## Test/Build Signals
Build should resolve RK808 MFD register definitions, clock APIs, and ASoC symbols. Probe should occur as an MFD child, enable `mclk`, initialize the parent regmap, and register `rk817-hifi`. Runtime tests should verify HP/SPK mux exclusivity, speaker and headphone DAPM paths, MICL/MICR capture, differential mic property behavior, S16 and S24/S32 stream setup, digital mute, and clock disable on platform removal.
