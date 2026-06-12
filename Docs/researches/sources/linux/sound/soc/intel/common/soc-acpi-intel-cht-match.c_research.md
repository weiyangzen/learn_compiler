# Research: sources/linux/sound/soc/intel/common/soc-acpi-intel-cht-match.c

## Purpose
This file provides Cherry Trail/Braswell ACPI machine matches and DMI quirks for systems with unreliable tablet firmware tables.

## Important APIs/Data Structures
It exports `snd_soc_acpi_intel_cherrytrail_machines`. Important helpers include `cht_quirk()` for Microsoft Surface 3 RT5645 selection, `cht_ess8316_quirk()` to reject false ESS8316 DSDT entries, and `lenovo_yt3_x90_quirk()` for a Lenovo Yoga Tab 3 Pro system missing codec ACPI data. Codec lists cover RT5640, RT5670/RT5672, RT5645-family, and DA7213.

## Control Flow
The match table is scanned by codec/list entries. Selected entries may invoke machine quirks that return an alternate machine, the original machine, or `NULL` to skip the entry. The Lenovo wildcard entry matches the SST controller ID and depends on its quirk to accept only the intended DMI system. Optional no-codec support is last.

## Dependencies
It includes Linux DMI and Intel ASoC ACPI match headers. Firmware paths use `intel/fw_sst_22a8.bin`; SOF topology names identify CHT-compatible topologies.

## Integration Points
The table is consumed by common Intel ACPI matching and maps some Cherry Trail devices to Bay Trail or CHT/BSW machine drivers based on codec wiring.

## Risks
DMI quirks intentionally compensate for broken firmware; missing DMI coverage can produce a wrong machine or no machine. False ESS8316 entries are skipped only for known systems. The wildcard SST-controller entry must remain near the end so real codec entries win first.

## Test/Build Signals
Build signals include exported `snd_soc_acpi_intel_cherrytrail_machines`. Runtime signals include Surface 3 selecting RT5645, false ESS8316 systems skipping that match, Lenovo YT3-X90 selecting WM5102, and normal codec systems selecting their matching topology.
