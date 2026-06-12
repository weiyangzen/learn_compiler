# Research: sources/linux/sound/soc/sprd/Makefile

## Purpose
This Makefile maps Spreadtrum ASoC Kconfig symbols to build objects.

## Important APIs/Data Structures
It defines `snd-soc-sprd-platform-y := sprd-pcm-dma.o sprd-pcm-compress.o`, builds that compound object for `CONFIG_SND_SOC_SPRD`, and builds `sprd-mcdt.o` for `CONFIG_SND_SOC_SPRD_MCDT`.

## Control Flow
Kbuild includes the platform PCM/compress object and optional MCDT object based on Kconfig.

## Dependencies
It depends on the local Kconfig symbols and source files outside this work item for actual PCM/compress/MCDT implementation.

## Integration Points
The platform object provides Spreadtrum PCM and compressed stream support, while MCDT provides shared multi-channel data transfer services.

## Risks
This work item only includes the Kconfig and Makefile, so behavior of the referenced C files must be researched separately. Incorrect symbol selection could omit required MCDT support.

## Test/Build Signals
Enable `CONFIG_SND_SOC_SPRD` and `CONFIG_SND_SOC_SPRD_MCDT` as built-in and modules to verify object composition and link results.
