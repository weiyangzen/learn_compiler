# Research: sources/linux/sound/soc/intel/common/soc-acpi-intel-ehl-match.c

## Purpose
This file defines Elkhart Lake ACPI machine matches for Intel ASoC.

## Important APIs/Data Structures
It exports `snd_soc_acpi_intel_ehl_machines`, containing one concrete RT5660 entry with driver `ehl_rt5660` and topology `sof-ehl-rt5660.tplg`, followed by a terminator.

## Control Flow
The match core scans the table and selects the RT5660 machine when ACPI ID `10EC5660` is present.

## Dependencies
It includes `sound/soc-acpi.h` and `sound/soc-acpi-intel-match.h` for match structure definitions and export use.

## Integration Points
The exported EHL array is linked into the common Intel match module and consumed by Intel SOF/SST probe paths that need platform-specific machine data.

## Risks
Only RT5660 is represented here; other EHL board designs require additional entries elsewhere or future expansion. A topology filename mismatch would prevent SOF card creation.

## Test/Build Signals
Build signal is successful export of `snd_soc_acpi_intel_ehl_machines`. Runtime signal is matching `10EC5660` and loading `sof-ehl-rt5660.tplg`.
