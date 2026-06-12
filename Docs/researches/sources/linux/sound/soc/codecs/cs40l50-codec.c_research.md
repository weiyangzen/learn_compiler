# Research: sources/linux/sound/soc/codecs/cs40l50-codec.c

## Purpose
This file provides the ASoC codec/platform subdriver for the CS40L50 haptic device's I2S/ASP playback path. It registers a playback-only DAI, configures ASP format and word length, and switches the device PLL reference between MCLK and BCLK around DAPM power events.

## Important APIs/Data Structures
- `struct cs40l50_codec` stores device, regmap, cached DAI format bits, BCLK ratio, and sample rate.
- `struct cs40l50_pll_config` and `cs40l50_pll_cfg[]` map supported reference frequencies to PLL config codes.
- `cs40l50_swap_ext_clk()` opens the PLL loop, writes reference frequency/source fields, and closes the loop.
- `cs40l50_clk_en()` is the DAPM supply event that sends DSP playback commands and swaps clock source.
- `cs40l50_set_dai_fmt()`, `cs40l50_hw_params()`, and `cs40l50_set_dai_bclk_ratio()` implement the DAI ops.
- `cs40l50_codec_driver_probe()` is the platform-driver probe using parent MFD data.

## Control Flow
Platform probe retrieves the parent `struct cs40l50`, allocates codec state, reuses the parent regmap, and registers the ASoC component and one DAI. Component probe defaults the BCLK ratio to 32. DAI format setup only accepts codec bit/frame clock consumer mode and I2S, with four normal/inverted clock combinations. `hw_params` caches the PCM rate, writes ASP RX word length, folds RX width into cached format bits, and updates `ASP_CONTROL2`. On DAPM post-power-up, the driver stops any prior playback, starts I2S DSP mode, then switches PLL reference to BCLK using `bclk_ratio * rate`; on pre-power-down it switches back to MCLK.

## Dependencies
The file depends on the CS40L50 MFD core (`<linux/mfd/cs40l50.h>`), regmap, ASoC, PCM params, bitfield helpers, and `cs40l50_dsp_write()` commands such as `CS40L50_STOP_PLAYBACK` and `CS40L50_START_I2S`.

## Integration Points
This is a child platform driver named `"cs40l50-codec"` under the MFD device. It integrates with ASoC through DAPM widgets/routes (`ASP PLL`, `ASPRX1`, `ASPRX2`, `OUT`) and a DAI named `"cs40l50-pcm"` supporting 48 kHz, 1-2 playback channels, and 16/24-bit little-endian formats.

## Risks
PLL reference switching depends on `codec->rate` and `codec->bclk_ratio` having been set before DAPM enables the ASP PLL. Unsupported BCLK frequencies cause `cs40l50_get_clk_config()` to return `-EINVAL`, so machine drivers must choose a supported ratio. `codec->daifmt` is updated cumulatively in `hw_params`; repeated format/params changes should be reviewed for stale width bits.

## Test/Build Signals
Build success requires the MFD parent definitions and DSP command helper to be available. Runtime signals include successful platform probe under the MFD, accepted I2S format, accepted BCLK-derived PLL frequency, and clean DAPM transitions between MCLK idle and BCLK playback reference.
