# Research: sources/linux/sound/soc/amd/acp/amd-acpi-mach.c

## Purpose
This file provides ACPI machine-match tables for non-SoundWire AMD ACP legacy platforms. The PCI parent uses these tables to select the appropriate machine driver for Renoir, Rembrandt, ACP63, and ACP70 non-SDW configurations.

## Important APIs/Data Structures
It exports `snd_soc_acpi_amd_acp_machines[]`, `snd_soc_acpi_amd_rmb_acp_machines[]`, `snd_soc_acpi_amd_acp63_acp_machines[]`, and `snd_soc_acpi_amd_acp70_acp_machines[]` in namespace `SND_SOC_ACP_COMMON`. Codec quirk lists `amp_rt1019` and `amp_max` refine matches for RT1019 and MAX98360A amplifier combinations.

## Control Flow
The file is table-only. ACPI matching compares codec IDs and optional codec-list quirks, then returns `.drv_name` values such as `acp3xalc56821019`, `renoir-acp`, `acp3x-es83xx`, `rembrandt-acp`, `acp63-acp`, or `acp70-acp`.

## Dependencies
It depends on `sound/soc-acpi.h`. Runtime consumers include `acp-pci.c`, machine-selection logic declared in `amd.h`, and platform machine drivers.

## Integration Points
The PCI probe assigns one of these arrays to `chip->machines` based on ACP revision. Machine-driver names here must match platform drivers provided elsewhere in the ACP/Raven/legacy tree.

## Risks
Incorrect ACPI IDs or `.drv_name` strings prevent card creation even when the hardware is present. Codec-list quirks can cause one board variant to bind to another if IDs overlap.

## Test/Build Signals
Build validation is exported symbol resolution. Runtime validation includes ACPI match logs, creation of the expected machine platform device, and successful card registration for each listed codec combination.
