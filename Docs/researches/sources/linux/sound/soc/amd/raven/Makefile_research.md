# Research: sources/linux/sound/soc/amd/raven/Makefile

## Purpose

The Raven Makefile selects the ACP3x PCI parent, I2S DMA component, and I2S CPU DAI objects for Raven Ridge audio support.

## Important APIs/Data Structures

- `snd-pci-acp3x-y := pci-acp3x.o` builds the PCI platform-device parent.
- `snd-acp3x-pcm-dma-y := acp3x-pcm-dma.o` builds the PCM DMA component.
- `snd-acp3x-i2s-y := acp3x-i2s.o` builds the CPU DAI driver.
- `obj-$(CONFIG_SND_SOC_AMD_ACP3x)` controls all three Raven objects.

## Control Flow

Kbuild includes this file when descending into the Raven directory. If `CONFIG_SND_SOC_AMD_ACP3x` is enabled, it links all three modules/objects so the PCI driver can create platform devices that bind to the DMA and I2S drivers.

## Dependencies

The file depends on the kernel Kbuild system and the `CONFIG_SND_SOC_AMD_ACP3x` Kconfig symbol. The object names must match source files and module driver aliases used by the platform-device creation code.

## Integration Points

This build file ties `pci-acp3x.c`, `acp3x-pcm-dma.c`, and `acp3x-i2s.c` into one generation-specific driver set. The PCI driver's child names must correspond to the platform drivers compiled by this Makefile.

## Risks

Omitting one object breaks runtime binding even if the parent PCI driver probes. Building only the DAI or DMA piece would leave ASoC links unresolved because Raven separates the CPU DAI and PCM DMA platform components.

## Test/Build Signals

Build output should include `snd-pci-acp3x`, `snd-acp3x-pcm-dma`, and `snd-acp3x-i2s` when `CONFIG_SND_SOC_AMD_ACP3x` is enabled. Runtime binding is visible when the PCI driver registers ACP3x child platform devices and the matching platform drivers probe.
