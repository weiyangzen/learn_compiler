# Research: sources/linux/sound/soc/uniphier/Makefile

## Purpose
This Makefile maps UniPhier ASoC Kconfig symbols to object files and composes the shared AIO CPU module from its implementation units.

## Important APIs/Data Structures
`snd-soc-uniphier-aio-cpu-y` combines `aio-core.o`, `aio-dma.o`, `aio-cpu.o`, and `aio-compress.o`. `snd-soc-uniphier-aio-ld11-y`, `snd-soc-uniphier-aio-pxs2-y`, and `snd-soc-uniphier-evea-y` define one-object modules for the SoC-specific AIO and codec drivers. `obj-$(CONFIG_...)` lines connect these module objects to Kconfig symbols.

## Control Flow
There is no runtime control flow. Build control flow is conditional: selected Kconfig symbols add corresponding module objects to the kernel build.

## Dependencies
The Makefile depends on symbols declared in the same directory's Kconfig. The shared AIO module assumes the presence of `aio-dma.o`, `aio-core.o`, `aio-cpu.o`, and `aio-compress.o` in the UniPhier source directory.

## Integration Points
`CONFIG_SND_SOC_UNIPHIER_AIO` builds the shared CPU/compress/DMA/core support used by LD11 and PXs2 drivers. EVEA codec support builds independently as `snd-soc-uniphier-evea.o`.

## Risks
Object composition means missing symbols across `aio-core`, `aio-dma`, `aio-cpu`, and `aio-compress` fail at link time. The Makefile does not encode source-level dependencies beyond object grouping.

## Test/Build Signals
The main build signal is successful module or built-in linking for each Kconfig combination: AIO alone, LD11/PXs2 selecting AIO, and EVEA codec support.
