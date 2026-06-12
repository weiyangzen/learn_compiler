# Research: sources/linux/sound/soc/intel/common/Makefile

## Purpose
This Makefile composes the Intel ASoC ACPI common match modules. It selects which platform match-table objects are linked into `snd-soc-acpi-intel-match` and which object builds the separate SDCA quirks module.

## Important APIs/Data Structures
The main build variables are `snd-soc-acpi-intel-match-y`, `snd-soc-acpi-intel-sdca-quirks-y`, `obj-$(CONFIG_SND_SOC_ACPI_INTEL_MATCH)`, and `obj-$(CONFIG_SND_SOC_ACPI_INTEL_SDCA_QUIRKS)`. The match module aggregates BYT/CHT/HSW/BDW/SKL/KBL/BXT/GLK/CNL/CFL/CML/ICL/TGL/EHL/JSL/ADL/RPL/MTL/ARL/LNL/PTL/NVL/HDA, SoundWire mockup, topology helper, and SSP common objects.

## Control Flow
Kbuild expands the `*-y` object lists when the corresponding Kconfig symbols are enabled. There is no runtime control flow; ordering controls link composition and symbol availability for the common match module.

## Dependencies
The Makefile depends on Kbuild conventions and the listed C files. It assumes `soc-acpi-intel-tgl-match.o`, `sof-function-topology-lib.o`, and `soc-acpi-intel-ssp-common.o` exist even though they are outside this work item.

## Integration Points
The built modules export `snd_soc_acpi_intel_*_machines` arrays used by Intel ASoC/SOF platform selection code. The SDCA quirks object is built as its own module behind `CONFIG_SND_SOC_ACPI_INTEL_SDCA_QUIRKS`.

## Risks
Missing an object here can make an exported match table unavailable even if its C file compiles. Ordering can matter for helper symbols and link-time inclusion. The listed match object set includes files not in this research subset, so full-module build behavior also depends on out-of-scope files.

## Test/Build Signals
Build signals are successful `CONFIG_SND_SOC_ACPI_INTEL_MATCH` and `CONFIG_SND_SOC_ACPI_INTEL_SDCA_QUIRKS` module builds with no unresolved symbols. Runtime signals are platform match arrays available to Intel machine-driver selection.
