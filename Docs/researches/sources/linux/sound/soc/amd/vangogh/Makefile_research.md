# Research: sources/linux/sound/soc/amd/vangogh/Makefile

## Purpose

The Vangogh Makefile selects ACP5x PCI, I2S CPU DAI, PCM DMA, and optional machine-driver objects for Vangogh audio support.

## Important APIs/Data Structures

- `snd-pci-acp5x-y := pci-acp5x.o` builds the ACP5x PCI parent.
- `snd-acp5x-i2s-y := acp5x-i2s.o` builds the CPU DAI driver.
- `snd-acp5x-pcm-dma-y := acp5x-pcm-dma.o` builds the PCM DMA component.
- `snd-soc-acp5x-mach-y := acp5x-mach.o` builds the NAU8821 plus speaker-codec machine driver.
- `CONFIG_SND_SOC_AMD_ACP5x` controls low-level ACP5x objects; `CONFIG_SND_SOC_AMD_VANGOGH_MACH` controls the machine object.

## Control Flow

Kbuild includes the low-level PCI, I2S, and PCM DMA pieces when ACP5x support is enabled. The machine driver is appended separately based on the Vangogh machine Kconfig symbol.

## Dependencies

The file depends on Kbuild and the two Vangogh Kconfig symbols. Object names must match source filenames and the platform-device names created by `pci-acp5x.c`.

## Integration Points

This build file links the Vangogh parent/child stack: the PCI driver creates `acp5x_i2s_dma`, `acp5x_i2s_playcap`, and `acp5x_mach`; the selected objects provide the matching platform drivers.

## Risks

Disabling the machine object can leave low-level I2S devices present without a registered card. Omitting either I2S or PCM DMA object prevents ASoC link resolution because Vangogh separates CPU DAI programming from PCM DMA management.

## Test/Build Signals

Build output should show `snd-pci-acp5x`, `snd-acp5x-i2s`, and `snd-acp5x-pcm-dma` with ACP5x enabled, plus `snd-soc-acp5x-mach` with Vangogh machine support. Runtime binding should show parent and child platform drivers probing.
