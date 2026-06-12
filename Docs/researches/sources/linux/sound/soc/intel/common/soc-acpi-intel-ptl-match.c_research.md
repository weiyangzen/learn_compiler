# Research: sources/linux/sound/soc/intel/common/soc-acpi-intel-ptl-match.c

## Purpose
This file defines Panther Lake ACPI match tables for direct SSP/I2S machines and SoundWire configurations.

## Important APIs/Data Structures
It exports `snd_soc_acpi_intel_ptl_machines` and `snd_soc_acpi_intel_ptl_sdw_machines`. Direct matches include PTL ES83x6, RT5682, and LT6911 HDMI layouts. SoundWire data covers mockup layouts plus CS42L43/CS35L56, RT722/RT1320, RT713/RT712 VB variants, and RVP-style RT711. VB entries use `snd_soc_acpi_intel_sdca_is_device_rt712_vb`.

## Control Flow
The direct table matches codec IDs and codec-list quirks for SSP topologies. SoundWire matching checks link masks and ADR arrays in order, using SDCA machine checks for VB-sensitive Realtek layouts before selecting `sof_sdw` topology files.

## Dependencies
It includes Intel ASoC ACPI match headers, SSP common helpers, SDW mockup declarations, and SDCA quirk support.

## Integration Points
The exported arrays feed the Intel common match object. SoundWire entries integrate with `sof_sdw`; VB filtering integrates with the SDCA quirk helper.

## Risks
The table combines mockup and real layouts, so ordering must prevent unintended mockup matches on real systems. Several VB entries use similar topology names and link masks; ADR arrays and machine checks carry the distinguishing information. SDCA quirk availability is required for those filters.

## Test/Build Signals
Build signals include exported PTL arrays and SDCA quirk references resolving. Runtime signals include correct PTL SSP machine selection, SoundWire link-mask matching, VB checks accepting only compatible devices, and successful `sof-ptl-*` topology load.
