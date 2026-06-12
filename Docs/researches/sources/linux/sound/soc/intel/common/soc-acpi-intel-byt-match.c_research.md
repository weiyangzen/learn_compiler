# Research: sources/linux/sound/soc/intel/common/soc-acpi-intel-byt-match.c

## Purpose
This file provides Bay Trail ACPI machine matches and DMI quirks for tablets and small systems with ambiguous or incorrect codec ACPI data.

## Important APIs/Data Structures
It exports `snd_soc_acpi_intel_baytrail_machines`. It defines DMI callbacks that set `byt_machine_id`, alternate machine descriptors for RT5672 and Point of View P1006W, codec compatibility lists for RT5640, WM5102, DA7213, and RT5645, and optional no-codec support behind `CONFIG_SND_SOC_INTEL_BYT_CHT_NOCODEC_MACH`.

## Control Flow
`byt_quirk()` runs DMI matching for RT5640-compatible entries and can replace the default machine with RT5672 or RT5651-specific descriptors. The exported table is scanned in order from codec-list matches to explicit IDs; the optional no-codec entry is deliberately last so real codec matches win first.

## Dependencies
It includes Linux DMI and Intel ASoC ACPI match headers. It depends on firmware `intel/fw_sst_0f28.bin` for SST paths and SOF topology filenames for SOF paths.

## Integration Points
The table feeds Intel common ACPI matching for Bay Trail. Some entries intentionally reuse Cherry Trail/Braswell machine drivers where hardware wiring is compatible.

## Risks
Many systems share `10EC5640` while using different codecs, so DMI quirk coverage is critical. Optional no-codec matching can mask missing codec metadata if ordered incorrectly. Board strings and topology names must remain consistent with machine-driver assumptions.

## Test/Build Signals
Build signals include table export and optional no-codec compilation under its config. Runtime signals include DMI-specific Lenovo/Dell/AEGEX/Point-of-View devices selecting the intended machine and normal BYT boards loading the expected SST firmware or SOF topology.
