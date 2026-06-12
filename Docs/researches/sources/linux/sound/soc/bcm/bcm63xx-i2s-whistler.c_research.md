# Research: sources/linux/sound/soc/bcm/bcm63xx-i2s-whistler.c

## Purpose
This file implements the Broadcom BCM63XX Whistler I2S ASoC CPU DAI. It configures TX/RX I2S registers, manages clock-master selection between TX and RX blocks, sets the I2S clock rate, and delegates PCM platform registration to a companion BCM63XX PCM implementation.

## Important APIs and Data Structures
- `struct bcm_i2s_priv` from `bcm63xx-i2s.h` holds device, regmap, clock, substreams, and DMA descriptor pointers.
- `brcm_i2s_regmap_config` defines 32-bit MMIO regmap access with register readability, writability, and volatility callbacks.
- `bcm63xx_i2s_dai_ops` supplies startup, shutdown, and hw_params.
- `bcm63xx_i2s_dai` advertises stereo S32_LE playback/capture from 8 kHz to 192 kHz with symmetric rate and channels.

## Control Flow
Probe allocates private data, gets `i2sclk`, maps registers, initializes regmap, disables pad-level loopback through `I2S_MISC_CFG`, registers the DAI component, stores driver data, and calls `bcm63xx_soc_platform_probe()` for PCM setup. `hw_params()` sets the I2S clock rate to the requested sample rate. Startup configures TX or RX data alignment/clock/data enable bits, initializes interrupt thresholds, and selects master/slave mode so only one side generates bus clocks. Shutdown reverses stream enables, restores interrupt thresholds, and may transfer master role to the still-enabled opposite direction.

## Dependencies
The driver depends on MMIO regmap, common clocks, platform resources, ASoC DAI APIs, and companion functions declared in `bcm63xx-i2s.h` and implemented by the BCM63XX PCM source.

## Integration Points
The compatible string is `brcm,bcm63xx-i2s`, and the platform driver name is `brcm-i2s`. The Makefile builds this with `bcm63xx-pcm-whistler.o` into `snd-soc-63xx`, so I2S DAI and PCM platform registration are coupled.

## Risks
The clock rate is set directly to the PCM sample rate, so clock-tree semantics must match hardware expectations. TX/RX master handoff is stateful and depends on register bits from the opposite block. The driver supports only stereo S32_LE. PCM integration is external to this file, so failures in `bcm63xx_soc_platform_probe()` leave the DAI registered only if devm cleanup later unwinds.

## Test and Build Signals
Build with `SND_BCM63XX_I2S_WHISTLER` should compile the aggregate module with the companion PCM implementation. Runtime checks should cover probe, pad loopback disable, playback/capture startup and shutdown ordering, simultaneous stream master handoff, S32_LE stereo constraints, and PCM platform registration/removal.
