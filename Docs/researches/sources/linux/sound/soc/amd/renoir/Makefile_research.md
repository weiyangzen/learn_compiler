# Research: sources/linux/sound/soc/amd/renoir/Makefile

## Purpose

The Renoir Makefile selects the ACP3x Renoir PCI parent, PDM DMA component, and optional Renoir DMIC machine driver.

## Important APIs/Data Structures

- `snd-rn-pci-acp3x-y := rn-pci-acp3x.o` builds the PCI parent.
- `snd-acp3x-pdm-dma-y := acp3x-pdm-dma.o` builds the PDM DMA component.
- `snd-acp3x-rn-y := acp3x-rn.o` builds the machine driver.
- `CONFIG_SND_SOC_AMD_RENOIR` controls the PCI and PDM DMA objects.
- `CONFIG_SND_SOC_AMD_RENOIR_MACH` controls the machine driver object.

## Control Flow

Kbuild appends the Renoir parent and PDM DMA object when Renoir support is enabled. The machine object is selected separately so a kernel can build the low-level Renoir ACP/PDM support independently of the ASoC card glue.

## Dependencies

The file depends on Kbuild and the two Renoir Kconfig symbols. The object names must match the platform names registered by `rn-pci-acp3x.c` and the platform driver aliases in the PDM and machine files.

## Integration Points

This file links the Renoir subset: `rn-pci-acp3x.c` creates `acp_rn_pdm_dma`, `dmic-codec`, and `acp_pdm_mach`; `acp3x-pdm-dma.c` and `acp3x-rn.c` provide the matching platform drivers when configured.

## Risks

If `CONFIG_SND_SOC_AMD_RENOIR_MACH` is disabled while the parent still creates `acp_pdm_mach`, the low-level PDM device can exist without an ASoC card. If the PDM DMA object is omitted, the parent-created PDM platform device will not bind.

## Test/Build Signals

Build output should include `snd-rn-pci-acp3x` and `snd-acp3x-pdm-dma` with Renoir enabled, plus `snd-acp3x-rn` with the machine symbol. Runtime binding should show the parent PCI driver and the PDM/machine platform drivers probing.
