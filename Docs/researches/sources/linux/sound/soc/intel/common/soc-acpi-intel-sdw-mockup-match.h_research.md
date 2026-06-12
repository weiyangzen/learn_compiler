# Research: sources/linux/sound/soc/intel/common/soc-acpi-intel-sdw-mockup-match.h

## Purpose
This header declares reusable SoundWire mockup link-address arrays for Intel ACPI match files.

## Important APIs/Data Structures
It declares extern arrays `sdw_mockup_headset_1amp_mic`, `sdw_mockup_headset_2amps_mic`, `sdw_mockup_mic_headset_1amp`, and `sdw_mockup_multi_func`, all typed as `const struct snd_soc_acpi_link_adr[]`.

## Control Flow
The header has no runtime control flow. Including match files assign these arrays to `.links` in `struct snd_soc_acpi_mach` SoundWire entries.

## Dependencies
It assumes `struct snd_soc_acpi_link_adr` is visible from included ASoC ACPI headers in the including source. The definitions live in `soc-acpi-intel-sdw-mockup-match.c`.

## Integration Points
Used by platform match files that include mockup SoundWire configurations, including CNL/NVL/PTL-style tables in this work set.

## Risks
The declarations expose mockup data broadly; using them in production-oriented entries can cause synthetic topology matches. Type visibility depends on include ordering in users.

## Test/Build Signals
Build signals include successful extern resolution against the mockup C file. Runtime/test signals include platform match entries accepting the mockup link arrays when mock SoundWire devices are present.
