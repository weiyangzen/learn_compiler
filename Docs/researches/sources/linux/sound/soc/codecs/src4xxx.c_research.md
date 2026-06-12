# Research: sources/linux/sound/soc/codecs/src4xxx.c

## Purpose
This file implements the shared ASoC core for TI SRC4XXX/SRC4392 sample-rate converter, digital receiver/transmitter, and dual audio-port functionality.

## Important APIs/data structures
`struct src4xxx` stores the regmap, per-port master flags, configured MCLK, and device pointer. `src4xxx_controls` exposes SRC volume. DAPM widgets/routes model Port A/B routing, DIT source, SRC source, DIR input, and AIF capture/playback endpoints. `src4xxx_dai_driver[]` exposes `"src4xxx-portA"` and `"src4xxx-portB"` DAIs. Exported APIs are `src4xxx_probe()` and `src4xxx_regmap_config`.

## Control flow
Bus glue calls `src4xxx_probe()`, which allocates state, resets the chip, enables power, configures receiver clocking, and registers component/DAIs. `set_fmt` records master/slave mode and programs bus format. `set_sysclk` stores MCLK. `hw_params` uses the selected DAI ID to choose the port clock register, validates master-clock divisibility, programs TX divider and receiver PLL values for known MCLKs, and writes the port divider.

## Dependencies
The file depends on ASoC, TLV controls, regmap, sleep timing, and register definitions in `src4xxx.h`. It is bus-agnostic and used by `src4xxx-i2c.c`.

## Integration points
Machine drivers bind to Port A/B DAIs, select DAI format, and call `set_sysclk` before stream setup when codec master mode is used. DAPM controls expose internal routing between ports, DIR, SRC, and DIT blocks.

## Risks
`hw_params` only has explicit receiver PLL values for 24.576 MHz and 22.5792 MHz; other MCLKs continue with dummy PLL values and log info. The DAPM route list references `"SRC mclk source"`, but no widget with that name is declared in this file. Master mode requires exact `mclk / rate` ratios that map to a 0..3 divider.

## Test/build signals
Build signal is exported-symbol linkage with the I2C glue. Runtime tests should cover both DAIs, I2S/left/right-justified formats, codec master and slave modes, known and unknown MCLKs, and DAPM route creation.
