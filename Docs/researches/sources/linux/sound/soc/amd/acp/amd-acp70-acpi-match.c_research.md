# Research: sources/linux/sound/soc/amd/acp/amd-acp70-acpi-match.c

## Purpose
This file provides ACP7.0/7.1 SoundWire ACPI match tables. It enumerates supported codec combinations, endpoint layouts, optional SDCA machine checks, and SOF/legacy SoundWire machine-driver selections.

## Important APIs/Data Structures
The exported arrays are `snd_soc_acpi_amd_acp70_sdw_machines[]` and `snd_soc_acpi_amd_acp70_sof_sdw_machines[]`. Static endpoint and ADR data covers RT711/RT1316/RT714, RT722/RT1320, RT712 VB, RT721 with TAS2783, CS42L43/CS42L45, and CS35L56/CS35L63 amplifier arrangements. The RT712 VB row uses `snd_soc_acpi_amd_sdca_is_device_rt712_vb()` as a machine check.

## Control Flow
The file is declarative. ACPI/SoundWire enumeration matches link masks and ADR groups, optionally calls the SDCA machine check, then selects `amd_sdw` or `amd_sof_sdw`. SOF currently has an RT722-only table entry with firmware and topology filenames.

## Dependencies
It depends on `sound/soc-acpi.h`, `soc-acpi-amd-sdca-quirks.h`, and `../mach-config.h`. It conditionally imports the SDCA quirk namespace when enabled.

## Integration Points
`amd_sdw` and `amd_sof_sdw` parse these tables to create DAI links. ACP70 generation and PCI code identify revisions `0x70`, `0x71`, and `0x72`; SoundWire common helpers map those revisions to ACP70 CPU pins.

## Risks
This file has many near-duplicate ADR/link combinations, so copy/paste mistakes can cause false matches or wrong speaker grouping. Machine-check gating for RT712 VB depends on SoundWire peripheral quirk data being passed as the expected `sdw_amd_ctx` type. Match order matters.

## Test/Build Signals
Build requires SDCA quirk references to compile in both enabled and disabled configurations. Runtime signals include correct machine match on ACP70 systems, expected topology selection for SOF RT722, and absence of skipped or misdetected SoundWire devices.
