# Research: sources/linux/sound/soc/bcm/Makefile

## Purpose
This Makefile maps Broadcom ASoC Kconfig symbols to module objects. It covers BCM2835 I2S, Cygnus SSP/PCM, and BCM63XX Whistler I2S plus PCM support.

## Important APIs and Data Structures
- `snd-soc-bcm2835-i2s-y := bcm2835-i2s.o` builds the BCM2835 I2S module.
- `snd-soc-cygnus-y := cygnus-pcm.o cygnus-ssp.o` aggregates Cygnus PCM and SSP objects.
- `snd-soc-63xx-y := bcm63xx-i2s-whistler.o bcm63xx-pcm-whistler.o` aggregates BCM63XX I2S and PCM support.
- `obj-$(CONFIG_...)` lines connect each module aggregate to its Kconfig symbol.

## Control Flow
The kernel build system includes each module aggregate when the corresponding Broadcom ASoC config is enabled. Aggregate objects combine related DAI and PCM implementation files into one module.

## Dependencies
This file depends on Kconfig symbols from the adjacent Kconfig and on the named C sources. The BCM63XX aggregate depends on both the I2S Whistler file and a PCM Whistler companion.

## Integration Points
The Makefile is the build bridge for `bcm2835-i2s.c`, `bcm63xx-i2s-whistler.c`, and related Broadcom platform code. Machine drivers or device-tree instantiated platform devices then bind to the resulting modules.

## Risks
Object aggregation means removing or renaming one companion source breaks the whole module. Module names differ from individual source names, which matters for deployment and autoloading. Kconfig/source drift can leave objects unbuilt.

## Test and Build Signals
Build with `CONFIG_SND_BCM2835_SOC_I2S=m` should produce `snd-soc-bcm2835-i2s`. Build with `CONFIG_SND_BCM63XX_I2S_WHISTLER=m` should produce `snd-soc-63xx` containing both Whistler objects.
