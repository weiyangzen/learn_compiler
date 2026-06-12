# Research: sources/linux/sound/soc/intel/common/soc-acpi-intel-nvl-match.c

## Purpose
This file provides Nova Lake ACPI match placeholders and SoundWire mockup-based matches.

## Important APIs/Data Structures
It exports `snd_soc_acpi_intel_nvl_machines`, which is empty except for a terminator, and `snd_soc_acpi_intel_nvl_sdw_machines`, which contains mockup headset/amplifier/microphone SoundWire layouts using `sdw_mockup_headset_2amps_mic`, `sdw_mockup_headset_1amp_mic`, and `sdw_mockup_mic_headset_1amp`.

## Control Flow
Direct matching finds no I2S entries. SoundWire matching scans mockup entries first, matching link masks and selecting `sof_sdw` with NVL topology filenames.

## Dependencies
It includes Intel ASoC ACPI match headers and `soc-acpi-intel-sdw-mockup-match.h` for exported mockup link arrays.

## Integration Points
The exported arrays are linked into the common match module. Mockup links are shared with other platform match files and provide test coverage for generic SoundWire topology paths.

## Risks
The file appears oriented to early/mockup coverage; relying on it for production NVL boards would need real codec/link entries. Mockup entries must remain first only if test behavior is desired by callers.

## Test/Build Signals
Build signals include exported NVL arrays and mockup symbol resolution. Runtime signals include SDW mockup enumeration matching the specified link masks and loading `sof-nvl-*` topology files.
