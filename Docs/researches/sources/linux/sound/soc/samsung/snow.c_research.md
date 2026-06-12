# Research: sources/linux/sound/soc/samsung/snow.c

## Purpose
This machine driver supports Google Snow-family Exynos boards with MAX98090/MAX98091/MAX98095 codecs and Samsung I2S. It handles both newer child-node bindings with possible HDMI multi-codec support and older flat properties.

## Important APIs/data structures
`struct snow_priv` stores one dynamically populated DAI link and the I2S bus clock. `snow_card_hw_params` calculates a suitable I2S bus PLL rate for bit width and sample rate. `snow_late_probe` sets the codec MCLK to the fixed 24 MHz input. A static card template `snow_snd` supplies card metadata.

## Control flow
Probe allocates private data, fills a single DAI link from `links_*` component arrays, assigns DAI format and card fields, then tries the new `cpu`/`codec` child-node binding. In the new binding it parses CPU and codec DAIs, installs `snow_card_ops`, and obtains `i2s_opclk0`. In the old binding it parses `samsung,i2s-controller` and `samsung,audio-codec`. It sets the platform node to the CPU node, optionally parses `samsung,model`, stores private data, and registers the card. Remove releases nodes/codecs and the clock.

## Dependencies
Dependencies include ASoC, OF helpers, clock APIs, Samsung I2S, MAX9809x codec support, and a 24 MHz codec MCLK.

## Integration points
Compatible strings are `google,snow-audio-max98090`, `google,snow-audio-max98091`, and `google,snow-audio-max98095`. It uses `snd_soc_of_get_dai_link_codecs` for new bindings and direct phandles for old bindings.

## Risks
The `pll_rate` matching loop uses unsigned subtraction in a way that can match only rates close above the requested product; this is hardware-specific and should be regression-tested. In the old binding path `clk_i2s_bus` is not set but remove unconditionally calls `clk_put` on it. Static card data is reused with per-instance link assignment.

## Test/build signals
Build requires `CONFIG_SND_SOC_SNOW`, Samsung I2S, and MAX98090/MAX98095 support. Runtime signals include card registration for both binding styles, successful bus clock programming for supported rates/widths, and codec sysclk setup in late probe.
