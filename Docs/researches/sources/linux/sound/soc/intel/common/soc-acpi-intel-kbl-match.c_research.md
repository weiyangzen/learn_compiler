# Research: sources/linux/sound/soc/intel/common/soc-acpi-intel-kbl-match.c

## Purpose
This file defines Kaby Lake ACPI machine matches for Intel ASoC platforms.

## Important APIs/Data Structures
It exports `snd_soc_acpi_intel_kbl_machines`. Codec-list helpers identify combinations such as Nuvoton/Maxim, RT5663/RT5514, DA7219 with Max98357A/Max98927/Max98373, and other KBL codec variants. Entries set `drv_name`, legacy SST firmware `intel/dsp_fw_kbl.bin`, and sometimes SOF topology names.

## Control Flow
The match core scans ACPI IDs, applying `snd_soc_acpi_codec_list` where companion codec presence disambiguates repeated IDs like `DLGS7219` or `MX98927`. The first accepted entry determines machine driver and firmware/topology metadata.

## Dependencies
It includes Intel ASoC ACPI match headers and depends on codec-list quirk helpers. Several entries rely on legacy firmware filenames for SST paths.

## Integration Points
The exported table is consumed by Intel common ACPI matching for KBL platforms and feeds both legacy and SOF-style machine selection metadata.

## Risks
Duplicate primary IDs require companion codec quirks and correct ordering. Missing companion ACPI devices can lead to no match or wrong match. Some entries have firmware names without explicit SOF topology, so consuming driver path matters.

## Test/Build Signals
Build signal is exported `snd_soc_acpi_intel_kbl_machines`. Runtime signals include correct disambiguation of DA7219/Maxim variants and successful firmware/topology use by the selected driver path.
