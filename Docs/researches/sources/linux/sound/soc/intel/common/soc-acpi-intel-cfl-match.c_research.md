# Research: sources/linux/sound/soc/intel/common/soc-acpi-intel-cfl-match.c

## Purpose
This file provides Coffee Lake ACPI match table placeholders for Intel ASoC. Both direct machine and SoundWire machine arrays are empty terminator-only tables.

## Important APIs/Data Structures
It exports `snd_soc_acpi_intel_cfl_machines` and `snd_soc_acpi_intel_cfl_sdw_machines`, each containing only a terminating empty element.

## Control Flow
The ACPI match core can scan these arrays but will find no concrete machine entry. The file exists to satisfy platform-table references and keep Coffee Lake in the common object layout.

## Dependencies
It includes `sound/soc-acpi.h` and `sound/soc-acpi-intel-match.h` for `struct snd_soc_acpi_mach` and export context.

## Integration Points
The arrays are linked into the Intel common match module through the Makefile and may be referenced by platform driver-selection code even though they currently do not identify a machine.

## Risks
Because the tables are empty, any Coffee Lake audio support must be provided elsewhere or added here. Accidentally assuming this file provides real matches would lead to no machine being selected.

## Test/Build Signals
Build signals are the presence of both exported symbols. Runtime signal is absence of a CFL-specific match from these arrays; valid Coffee Lake systems should rely on another match path.
