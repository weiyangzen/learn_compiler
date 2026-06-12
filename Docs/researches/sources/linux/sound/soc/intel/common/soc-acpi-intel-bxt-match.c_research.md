# Research: sources/linux/sound/soc/intel/common/soc-acpi-intel-bxt-match.c

## Purpose
This file provides Broxton/Apollo Lake ACPI machine matches for Intel ASoC platforms. It maps codec ACPI IDs to legacy SST firmware or SOF topology choices and contains a small DMI-based quirk for one APL reference design path.

## Important APIs/Data Structures
It exports `snd_soc_acpi_intel_bxt_machines`. The table contains entries for ALC298, DA7219 with Max98357A, PCM512x, WM8804, TDF8532, and ESSX83x6. `bxt_codecs` and `essx_83x6` provide codec-list matching, while `apl_quirk()` can suppress one match depending on DMI data.

## Control Flow
The ACPI match core scans the table in order. Entries with `.id` match a single codec HID; entries with `.machine_quirk = snd_soc_acpi_codec_list` require additional codecs in `.quirk_data`; the TDF8532 entry runs `apl_quirk()` before accepting the match.

## Dependencies
It includes DMI support and Intel ASoC ACPI match headers. Firmware names and topology filenames are string contracts with firmware/topology packaging.

## Integration Points
The exported BXT machine table is linked into `snd-soc-acpi-intel-match.o`. Driver names map to platform machine drivers, while `.fw_filename` supports older SST firmware paths and `.sof_tplg_filename` supports SOF deployments.

## Risks
The DMI quirk affects match acceptance and must not reject valid non-RVP boards. ESSX83x6 topology suffixes are completed at runtime through topology quirk masks, so the base filename must remain compatible with that mechanism. Codec-list entries depend on companion amplifier ACPI devices being enumerated.

## Test/Build Signals
Build signals include successful export of `snd_soc_acpi_intel_bxt_machines`. Runtime signals include correct match for APL/BXT codec IDs, proper quirk handling for TDF8532, and successful firmware/topology load for the selected machine.
