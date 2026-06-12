# Research: sources/linux/sound/soc/intel/common/soc-acpi-intel-cnl-match.c

## Purpose
This file provides Cannon Lake ACPI machine matches for I2S and SoundWire platforms.

## Important APIs/Data Structures
It exports `snd_soc_acpi_intel_cnl_machines` and `snd_soc_acpi_intel_cnl_sdw_machines`. Direct entries cover RT274 and ESSX83x6. SoundWire data defines a single RT5682-on-link2 ADR setup and also references SDW mockup headset/amplifier/microphone layouts.

## Control Flow
I2S matching selects `cnl_rt274` or a runtime-suffixed ESSX83x6 topology. SoundWire matching scans link-mask entries for link2 RT5682 or mockup multi-link layouts, then binds `sof_sdw` with the selected topology.

## Dependencies
It includes Intel ASoC ACPI match headers and relies on `soc-acpi-intel-sdw-mockup-match.h` declarations for mockup link arrays. It also uses topology quirk masks for ESSX83x6.

## Integration Points
The exported arrays are part of the common Intel match module. SoundWire mockup entries provide test/development coverage for generic `sof_sdw` paths.

## Risks
Mockup entries are useful for testing but can be misleading if active in production matching contexts. The ESSX83x6 topology base name references CML-style suffixing despite a CNL table, so runtime topology generation must be understood before modifying it.

## Test/Build Signals
Build signals include exported CNL arrays and mockup symbol resolution. Runtime signals include CNL RT274 selection, link2 RT5682 SDW match, and topology load for the selected `sof-cnl-*` or mockup-based topology.
