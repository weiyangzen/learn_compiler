# Research: sources/linux/sound/soc/atmel/Makefile

## Purpose
This Makefile maps Atmel/Microchip ASoC Kconfig symbols to platform, PCM, CPU DAI, and machine-driver objects.

## Important APIs and Data Structures
It defines composite objects for `atmel-pcm-pdc`, `atmel-pcm-dma`, `atmel_ssc_dai`, `atmel-i2s`, Microchip I2S/SPDIF/PDMC, and board/peripheral drivers including WM8731, WM8904, CLASSD, PDMIC, TSE850, and Mikroe PROTO. Conditional `obj-$(CONFIG_...)` lines decide inclusion.

## Control Flow
There is no runtime flow. Build flow first composes helper objects, then conditionally includes PDC and DMA PCM helpers when `CONFIG_SND_ATMEL_SOC_SSC` is enabled and their helper configs are present. Machine-support objects are added by their board/peripheral Kconfig symbols.

## Dependencies
The file depends on the Kconfig symbols in the local Atmel Kconfig and on source files named in the composite definitions. It also reflects a built-in linkage constraint: PDC and DMA helpers must be built-in if an SSC user is built-in.

## Integration Points
This Makefile links shared SSC PCM backends with `atmel_ssc_dai.c`, standalone peripheral drivers such as `atmel-classd.c` and `atmel-pdmic.c`, and board machine drivers such as `atmel_wm8904.c`.

## Risks
Because helper inclusion is conditional on both `CONFIG_SND_ATMEL_SOC_SSC` and internal helper symbols, Kconfig/Makefile drift could yield missing exported registration functions. The file also includes objects outside this work item; those were not researched here.

## Test and Build Signals
Build signals are successful modular and built-in combinations for SSC PDC/DMA, I2S, CLASSD, PDMIC, and WM8904. Link signals include resolution of `atmel_pcm_*_platform_register()` and `atmel_ssc_set_audio()` for machine drivers.
