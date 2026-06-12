# Research: sources/linux/sound/soc/amd/acp/amd-acp63-acpi-match.c

## Purpose
This file provides ACP6.3 SoundWire ACPI match tables. It describes supported SoundWire codec address groupings, endpoint aggregation metadata, and machine-driver selections for SOF and legacy SoundWire stacks.

## Important APIs/Data Structures
The exported arrays are `snd_soc_acpi_amd_acp63_sof_sdw_machines[]` and `snd_soc_acpi_amd_acp63_sdw_machines[]`. Static data includes `snd_soc_acpi_endpoint`, `snd_soc_acpi_adr_device`, and `snd_soc_acpi_link_adr` entries for Realtek RT711/RT1316/RT714/RT722 and Cirrus CS42L43/CS42L45 with CS35L56/CS35L63 speaker amplifiers.

## Control Flow
The file contains data only. During ACPI enumeration, the ASoC ACPI layer compares discovered SoundWire link masks and ADRs against these arrays, then instantiates either `amd_sof_sdw` with firmware/topology metadata or `amd_sdw` for legacy operation.

## Dependencies
It depends on `sound/soc-acpi.h` and `../mach-config.h`. Runtime consumers are the ACP PCI/config selection path and the SoundWire machine drivers.

## Integration Points
The SOF table names firmware `sof-acp_6_3.ri` and topology `sof-acp_6_3-rt711-l0-rt1316-l0-rt714-l1.tplg`. Legacy entries bind to `amd_sdw`, whose driver parses these endpoints and creates DAI links using ACP63 CPU pin mapping.

## Risks
ADR values, link masks, endpoint numbers, and aggregation positions must match platform firmware exactly. Adding new rows in the wrong order can affect first-match behavior. Endpoint aggregation errors can swap left/right/four-speaker channels.

## Test/Build Signals
Build requires exported symbols to resolve for ACPI users. Runtime signals include successful ACPI match on ACP63 SoundWire systems, correct machine driver binding, expected codec prefixes in DAPM, and no missing-link or invalid endpoint parse errors.
