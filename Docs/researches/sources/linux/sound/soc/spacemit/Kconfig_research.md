# Research: sources/linux/sound/soc/spacemit/Kconfig

## Purpose
This Kconfig fragment defines SpacemiT K1 I2S ASoC support.

## Important APIs/Data Structures
The menu depends on `COMPILE_TEST || ARCH_SPACEMIT` and `HAVE_CLK`. `SND_SOC_K1_I2S` is a tristate option that selects generic DMAengine PCM and depends on `DMA_CMA`.

## Control Flow
There is no runtime control flow. Kconfig controls whether the K1 I2S driver is compiled.

## Dependencies
The driver needs clock framework support, DMA CMA, and generic DMAengine PCM.

## Integration Points
The symbol maps to `snd-soc-k1-i2s.o` in the local Makefile.

## Risks
The Kconfig does not explicitly depend on OF even though the driver is OF matched. Integrators must ensure DMA channel names and clocks are present in DT.

## Test/Build Signals
Build under `ARCH_SPACEMIT` and `COMPILE_TEST` with DMAengine enabled. Runtime signal is binding to `spacemit,k1-i2s` and successful PCM registration.
