# Research: sources/linux/sound/soc/ux500/Makefile

## Purpose

`Makefile` maps Ux500 ASoC Kconfig symbols to build targets. It groups the MSP I2S DAI implementation, dmaengine PCM platform wrapper, and MOP500 machine driver into separate composite objects.

## Important APIs/Data Structures

- `snd-soc-ux500-plat-msp-i2s-y` combines `ux500_msp_dai.o` and `ux500_msp_i2s.o`.
- `snd-soc-ux500-plat-dma-y` builds from `ux500_pcm.o`.
- `snd-soc-ux500-mach-mop500-y` combines `mop500.o` and `mop500_ab8500.o`.
- `obj-$(CONFIG_...)` lines attach each composite object to its Kconfig symbol.

## Control Flow

There is no runtime control flow. During kernel build, Kbuild compiles and links each composite object when the corresponding `CONFIG_SND_SOC_UX500_*` symbol is built in or as a module.

## Dependencies

The file depends on Kbuild conventions and the symbols defined in the local `Kconfig`. The composite objects depend on ALSA SoC, dmaengine PCM, PRCMU, regulator, clock, and AB8500 codec symbols configured elsewhere.

## Integration Points

The MSP I2S composite links the ASoC DAI layer (`ux500_msp_dai.o`) with the low-level MSP register programming layer (`ux500_msp_i2s.o`). The machine composite links board card registration (`mop500.o`) with AB8500-specific ops and controls (`mop500_ab8500.o`).

## Risks

Splitting related functionality across composite objects means missing Kconfig selection can cause unresolved integration at runtime rather than within one file. `mop500.o` requires `mop500_ab8500.o` for machine init/ops symbols, and `ux500_msp_dai.o` requires `ux500_msp_i2s.o` for open/close/trigger helpers.

## Test/Build Signals

Build validation is straightforward: enabling `CONFIG_SND_SOC_UX500_PLAT_MSP_I2S`, `CONFIG_SND_SOC_UX500_PLAT_DMA`, or `CONFIG_SND_SOC_UX500_MACH_MOP500` should create the matching `snd-soc-ux500-*` object or module with all listed object files linked.
