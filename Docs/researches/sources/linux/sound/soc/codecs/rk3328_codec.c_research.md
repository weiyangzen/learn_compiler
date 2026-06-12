# Research: sources/linux/sound/soc/codecs/rk3328_codec.c

## Purpose
`rk3328_codec.c` implements the Rockchip RK3328 internal codec ASoC driver. It registers a platform codec component and one DAI, configures the playback DAC interface, performs headphone/speaker power and depop sequencing, controls an optional external mute GPIO, and initializes the MMIO regmap and clocks needed by the codec block.

## Important APIs/Data Structures
`struct rk3328_codec_priv` stores the MMIO regmap, optional mute GPIO, `mclk`, `pclk`, cached system clock value, and speaker depop delay. `rk3328_codec_reg_defaults` supplies flat regcache defaults for the small DAC register range. The power sequences are table-driven with `struct rk3328_reg_msk_val` arrays `playback_open_list` and `playback_close_list`. `rk3328_dai_ops` provides `.hw_params`, `.set_fmt`, `.mute_stream`, `.startup`, and `.shutdown`; `rk3328_dai` exposes DAI `rk3328-hifi`.

## Control Flow
Platform probe obtains the GRF syscon, enables the I2S-to-codec path through GRF, parses optional `spk-depop-time-ms`, gets an optional `mute` GPIO or applies a Rock64 legacy fallback, enables `mclk` at `INITIAL_FREQ`, enables `pclk`, maps the MMIO resource, creates the regmap, stores private data, and registers the ASoC component and DAI. Component probe resets the codec and performs a precharge power-on sequence.

Playback startup runs `rk3328_codec_open_playback()`: it sets a small precharge current, walks the open sequence one register update at a time, waits the configured depop delay, unmutes the external GPIO, and sets headphone output gains to `OUT_VOLUME`. Shutdown mutes the external GPIO, drops gains, walks the close sequence, resets the codec to work around sample-rate changes from 48 kHz to 44.1 kHz, and restores precharge current. `set_fmt` programs slave/master and PCM/I2S/left/right-justified modes. `hw_params` maps PCM sample format to valid data length and forces a 32-bit word length with DAC reset disabled.

## Dependencies
The file depends on platform probing, OF, syscon regmap, MMIO regmap, clocks, optional GPIO descriptors, delays, and ALSA SoC/PCM params APIs. It uses all register and bit definitions from `rk3328_codec.h`.

## Integration Points
The OF compatible is `rockchip,rk3328-codec`, and the DAI name is `rk3328-hifi`. Device tree must provide `rockchip,grf`, `mclk`, `pclk`, and the MMIO resource; it may provide `spk-depop-time-ms` and a `mute` GPIO. The GRF writes enable the SoC-level codec/I2S connection, while the ASoC DAI operations are called by the board machine driver during PCM startup, format setup, and stream parameter negotiation.

## Risks
There is no platform remove callback, so enabled clocks are not explicitly disabled on driver unbind after successful probe. The DAI advertises capture support, but the implementation is playback-oriented and startup/shutdown power sequences always operate the playback path. Probe has a duplicated `return 0;` in `rk3328_codec_probe()`. Many regmap operations ignore errors. Resetting the codec on each playback close is an intentional workaround but can discard register state expected by later paths if more controls are added.

## Test/Build Signals
Build should resolve clk, GPIO, syscon, regmap, dmaengine PCM include dependencies, and ASoC symbols with the RK3328 codec config enabled. Probe should not report missing `rockchip,grf`, `mclk`, or `pclk`; it should register DAI `rk3328-hifi`. Runtime tests should verify startup/shutdown depop sequencing, optional mute GPIO polarity, master/slave and audio format programming, S16/S20_3LE/S24/S32 playback, mute/unmute behavior, and the 48 kHz to 44.1 kHz transition workaround.
