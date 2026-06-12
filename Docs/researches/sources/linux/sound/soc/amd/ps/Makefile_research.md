# Research: sources/linux/sound/soc/amd/ps/Makefile

## Purpose

This Kbuild file selects Pink Sardine AMD ACP platform objects for the ALSA SoC tree. It groups object files into module targets and wires those targets to `CONFIG_SND_SOC_AMD_PS` and `CONFIG_SND_SOC_AMD_PS_MACH`.

## Important APIs/Data Structures

The build targets are `snd-pci-ps-y`, `snd-ps-pdm-dma-y`, `snd-soc-ps-mach-y`, and `snd-ps-sdw-dma-y`. They collect `pci-ps.o`, `ps-common.o`, `ps-pdm-dma.o`, `ps-mach.o`, and `ps-sdw-dma.o`. The `obj-$(CONFIG_...)` assignments decide whether those composite objects are built.

There are no C APIs or data structures in this file; the important interface is the Kbuild naming convention that maps configuration symbols to object aggregation.

## Control Flow

Build-time control flow is conditional on Kconfig symbols. When `CONFIG_SND_SOC_AMD_PS` is enabled, the PCI/common, PDM DMA, and SoundWire DMA objects are included. When `CONFIG_SND_SOC_AMD_PS_MACH` is enabled, the machine driver object is included.

## Dependencies

This file depends on Linux Kbuild semantics. It assumes the named source files exist in the same directory and that Kconfig symbols `CONFIG_SND_SOC_AMD_PS` and `CONFIG_SND_SOC_AMD_PS_MACH` are defined by the surrounding kernel configuration.

## Integration Points

The Makefile integrates Pink Sardine ACP support into the kernel audio build. The PCI/common object provides platform discovery and shared ACP functionality, PDM and SoundWire DMA objects provide controller support, and the machine target hooks board-level ASoC routing when its machine Kconfig is enabled.

## Risks

If object aggregation gets out of sync with source filenames, builds fail with missing object errors. Splitting machine support behind `CONFIG_SND_SOC_AMD_PS_MACH` means a configuration can build the controller pieces without the board machine driver. Since `ps-common.o` is grouped only under `snd-pci-ps-y`, code in the other module targets must not assume it is linked into their own module unless the dependency is handled externally.

## Test/Build Signals

The main signals are Kbuild success for configurations with `CONFIG_SND_SOC_AMD_PS` enabled, `CONFIG_SND_SOC_AMD_PS_MACH` enabled, both enabled, or both disabled. Link errors, missing symbol errors, or module load failures indicate dependency mistakes. Runtime audio bring-up is needed to confirm the selected objects register the expected PCI, PDM DMA, SoundWire DMA, and machine components.
