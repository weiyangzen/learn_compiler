# Research: sources/linux/sound/soc/intel/Kconfig

## Purpose
This Kconfig file defines the Intel ASoC platform-driver menu for SST, CATPT, Atom HiFi2, ACPI match helpers, Keembay, AVS, and board/codec submenus.

## Important APIs/Data Structures
Major symbols include `SND_SOC_INTEL_SST_TOPLEVEL`, `SND_SOC_INTEL_CATPT`, `SND_SOC_INTEL_HASWELL`, `SND_SST_ATOM_HIFI2_PLATFORM`, `SND_SST_ATOM_HIFI2_PLATFORM_PCI`, `SND_SST_ATOM_HIFI2_PLATFORM_ACPI`, `SND_SOC_ACPI_INTEL_MATCH`, `SND_SOC_ACPI_INTEL_SDCA_QUIRKS`, `SND_SOC_INTEL_KEEMBAY`, and `SND_SOC_INTEL_AVS`.

## Control Flow
The file opens an Intel menu, exposes a top-level SST gate, conditionally presents CATPT and Atom options, conditionally defines ACPI helper symbols for SST or SOF, then defines Keembay and AVS options. It sources AVS board Kconfig and generic Intel board Kconfig before closing the menu.

## Dependencies
Dependencies include X86, ACPI, PCI, DMADEVICES, `SND_DMA_SGBUF`, COMMON_CLK, and architecture gates such as `ARCH_KEEMBAY`. Several options select supporting subsystems including ACPI match helpers, Intel DSP config, HDA DSP loader, topology, generic dmaengine PCM, and device coredump support.

## Integration Points
The symbols are consumed by `sources/linux/sound/soc/intel/Makefile` and nested Makefiles to include platform, DSP, and board drivers. `source` statements integrate additional Kconfig trees under `sound/soc/intel/avs/boards` and `sound/soc/intel/boards`.

## Risks
Several options are mutually constrained by platform firmware and DSP selection, especially Baytrail/Cherrytrail Atom versus SOF support. Helper symbols are not meant for direct user selection, so dependency mistakes can expose or omit required ACPI tables.

## Test/Build Signals
Menuconfig should gate SST children under `SND_SOC_INTEL_SST_TOPLEVEL` and expose ACPI helper symbols only through selections. Build validation should confirm selected symbols include matching directories from the Intel Makefile.
