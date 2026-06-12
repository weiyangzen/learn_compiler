# Research: sources/linux/sound/soc/intel/common/soc-acpi-intel-icl-match.c

## Purpose
This file defines Ice Lake ACPI machine matches for I2S/SSP and SoundWire audio configurations.

## Important APIs/Data Structures
It exports `snd_soc_acpi_intel_icl_machines` and `snd_soc_acpi_intel_icl_sdw_machines`. Direct matches include RT5682, RT1011, RT1015/RT1015P, and ESSX83x6. SoundWire tables define RVP and 3-in-1 layouts using RT711, RT1308, RT715, and SDCA variants.

## Control Flow
The table-driven matcher selects direct codec entries using ACPI IDs and codec-list quirks. SoundWire matching checks link masks and ADR arrays for RVP/default and 3-in-1 mono/stereo amplifier layouts, then selects `sof_sdw` topologies.

## Dependencies
It includes Intel ASoC ACPI match headers and uses SoundWire endpoint/ADR structures. Some entries rely on topology quirk masks to derive final topology filenames.

## Integration Points
The exported arrays feed the common Intel match module. SoundWire entries integrate with the generic SOF SoundWire machine driver.

## Risks
The file bridges early SoundWire layouts and SDCA variants, so link masks and ADR arrays must be precise. Direct and SoundWire table selection is controlled outside this file; wrong probe path selection would ignore the relevant array.

## Test/Build Signals
Build signals include both exported ICL arrays. Runtime signals include correct ICL codec match, SoundWire link discovery matching the expected topology, and successful loading of `sof-icl-*` files.
