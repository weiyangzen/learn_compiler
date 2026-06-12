# Research: sources/linux/sound/soc/intel/common/soc-acpi-intel-skl-match.c

## Purpose
This file defines Skylake ACPI machine matches for Intel ASoC.

## Important APIs/Data Structures
It exports `snd_soc_acpi_intel_skl_machines`. The table includes ALC286, Nuvoton/SSM4567, and Max98357A variants, all using firmware `intel/dsp_fw_release.bin`. `skl_codecs` identifies the companion codec for Nuvoton-based entries.

## Control Flow
The match core scans by ACPI ID. Entries with `snd_soc_acpi_codec_list` require the companion codec list before selecting a machine. The table terminates with an empty element.

## Dependencies
It includes Intel ASoC ACPI match headers and uses shared codec-list quirk logic.

## Integration Points
The exported SKL machine table is linked into the common Intel match object and consumed by Skylake SST/SOF driver-selection paths.

## Risks
Repeated or overlapping codec IDs rely on codec-list quirks for disambiguation. Firmware filename compatibility is required for legacy driver paths; missing SOF topology names indicate that consumers must know whether SOF is supported for these entries.

## Test/Build Signals
Build signal is export of `snd_soc_acpi_intel_skl_machines`. Runtime signals include correct SKL codec match and successful firmware load for the selected machine driver.
