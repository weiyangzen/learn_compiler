# Research: sources/linux/sound/soc/amd/yc/Makefile

## Purpose
This Makefile wires the AMD Yellow Carp ACP6x ASoC objects into the kernel build. It defines the object composition for the PCI ACP device, the PDM DMA component, and the Yellow Carp DMIC machine driver.

## Important APIs and Data Structures
The important build variables are `snd-pci-acp6x-y := pci-acp6x.o`, `snd-acp6x-pdm-dma-y := acp6x-pdm-dma.o`, and `snd-soc-acp6x-mach-y := acp6x-mach.o`. The `obj-$(CONFIG_...)` lines bind those composite objects to `CONFIG_SND_SOC_AMD_ACP6x` and `CONFIG_SND_SOC_AMD_YC_MACH`.

## Control Flow
There is no runtime control flow. Build flow is Kbuild-driven: enabling ACP6x support builds the PCI and PDM DMA modules, and enabling the YC machine config builds the card registration module.

## Dependencies
The file depends on Kbuild conventions and the Kconfig symbols declared elsewhere in the AMD ASoC tree. It assumes the three C sources named here exist and expose normal module/platform/PCI driver entry points.

## Integration Points
This Makefile integrates the Yellow Carp sources into `sound/soc/amd` builds. The resulting modules register the PCI parent device, child platform devices, the PDM DMA component, the dmic-codec link, and the machine card.

## Risks
The same `CONFIG_SND_SOC_AMD_ACP6x` selects both the PCI parent and PDM DMA object, so partial builds of only one half are not expressed here. Misnamed objects or mismatched module aliases would prevent child devices from binding even if compilation succeeds.

## Test and Build Signals
Build signals are that `CONFIG_SND_SOC_AMD_ACP6x=m/y` produces `snd-pci-acp6x` and `snd-acp6x-pdm-dma`, while `CONFIG_SND_SOC_AMD_YC_MACH=m/y` produces `snd-soc-acp6x-mach`. Runtime signal is the PCI driver creating platform devices that bind to the built child modules.
