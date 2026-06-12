# Research: sources/linux/sound/soc/codecs/inno_rk3036.c

## Purpose
`inno_rk3036.c` is the Rockchip RK3036 internal Inno codec driver. It exposes a playback-only stereo DAI, headphone volume and routing controls, DAC/headphone DAPM power graph, MMIO regmap access to codec registers, GRF selection for the analog codec, and bias-level precharge/discharge sequencing.

## Important APIs and Data Structures
- `struct rk3036_codec_priv` stores MMIO base, peripheral clock, regmap, and device pointer.
- Custom anti-pop control callbacks read and write the left/right headphone anti-pop fields in `INNO_R09`.
- `rk3036_codec_dapm_widgets[]` and routes model DAC power, VREF, clocks, DACs, headphone mixers, headphone output PGAs, switches, and `HPL`/`HPR` pins.
- `rk3036_codec_dai_set_fmt()` supports codec slave or master clocking plus DSP_A, I2S, right-justified, and left-justified formats.
- `rk3036_codec_dai_hw_params()` programs valid word length for S16/S20/S24/S32 and sets the DAC frame length and work bit.

## Control Flow
Platform probe maps the MMIO resource, initializes a 32-bit MMIO regmap, looks up the `"rockchip,grf"` syscon, writes `GRF_SOC_CON0` to select the analog codec, enables the `"acodec_pclk"` clock, stores private data, and registers the component and DAI. Component probe resets codec system and digital core bits; component remove resets again. Bias transitions write maximum charge current and select DAC precharge in standby or discharge in off.

At stream setup, `set_fmt` updates interface mode, pin direction, LR clock polarity, bit clock polarity, and DAC mode. `hw_params` updates valid word length, forces normal LR polarity, sets 32-bit frame word length, and starts DAC work. DAPM then powers the DAC supplies, clocks, mixers, and headphone outputs according to route usage and controls.

## Dependencies
The file depends on ASoC, DAPM, PCM parameter helpers, platform MMIO resources, regmap-mmio, clocks, and Rockchip syscon/GRF access. It includes `inno_rk3036.h` for register offsets and bit definitions.

## Integration Points
Device tree must provide `"rockchip,rk3036-codec"`, an MMIO resource, `"acodec_pclk"`, and a `"rockchip,grf"` phandle. Machine drivers bind to `"rk3036-codec-dai"` playback with 1 or 2 channels and supported rates from 8 kHz through 96 kHz.

## Risks
Probe fails if the GRF phandle is missing or the GRF write fails, so board DTS correctness is mandatory. The driver has no capture path and no explicit regulator handling. `rk3036_codec_antipop_put()` returns zero even when it changes a value, so user-space control change notification may be less informative. Clock disable is manual in error/remove paths, so future probe edits must preserve cleanup.

## Test and Build Signals
Build requires Rockchip syscon and regmap MMIO APIs. Runtime validation should show successful GRF selection, enabled `acodec_pclk`, registered playback DAI, functional headphone volume/switch/anti-pop controls, and correct register updates for each supported DAI format and sample width.
