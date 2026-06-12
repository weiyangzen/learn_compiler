# Research: sources/linux/sound/soc/intel/common/soc-acpi-intel-hsw-bdw-match.c

## Purpose
This file provides Haswell/Broadwell-era ACPI machine matches for Intel ASoC.

## Important APIs/Data Structures
It exports `snd_soc_acpi_intel_broadwell_machines`, with entries for RT286 (`INT343A`), RT5650 (`10EC5650`), RT5677 (`RT5677CE`), and Haswell RT5640 (`INT33CA`). Each entry selects a machine driver and SOF topology filename.

## Control Flow
The match core scans the static table and selects the first ACPI ID match. There are no runtime quirks in this file.

## Dependencies
It includes Linux DMI even though this file does not define DMI quirks, plus Intel ASoC ACPI match headers.

## Integration Points
The exported Broadwell machine array is consumed by Intel common ACPI matching and also aligns with the CATPT LPT/WPT machine IDs used by `catpt/device.c` for older SST/CATPT paths.

## Risks
The file groups Haswell and Broadwell style entries together, so topology names and driver names must remain compatible with the actual platform generation. No fallback is provided for unlisted codecs.

## Test/Build Signals
Build signal is export of `snd_soc_acpi_intel_broadwell_machines`. Runtime signal is matching one of the listed ACPI IDs and loading the corresponding `sof-bdw-*` topology.
