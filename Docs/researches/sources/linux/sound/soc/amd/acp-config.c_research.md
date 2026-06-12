# Research: sources/linux/sound/soc/amd/acp-config.c

## Purpose
This file implements shared AMD ACP configuration selection and ACPI machine tables used to choose between legacy ACP and SOF-based audio paths and to match codecs/topologies for AMD platforms.

## Important APIs and Data Structures
- `snd_amd_acp_find_config(struct pci_dev *pci)` is exported and returns ACP configuration flags based on PCI revision, ACPI properties, DMI quirks, or zero when no special path is selected.
- `config_table[]` maps PCI device IDs plus DMI matches to `FLAG_AMD_SOF` or `FLAG_AMD_LEGACY`.
- `acp70_acpi_flag_override_table[]` suppresses ACPI flag use for selected systems.
- Exported `snd_soc_acpi_mach` arrays include `snd_soc_acpi_amd_sof_machines`, `snd_soc_acpi_amd_vangogh_sof_machines`, `snd_soc_acpi_amd_rmb_sof_machines`, `snd_soc_acpi_amd_acp63_sof_machines`, and `snd_soc_acpi_amd_acp70_sof_machines`.
- Codec-list helpers include `amp_rt1019`, `amp_max`, and `amp_max98388`.

## Control Flow
For ACP PCI devices with revision zero, `snd_amd_acp_find_config()` returns no flags. For ACP 7.0 or newer revisions it reads the ACPI `acp-audio-config-flag` property unless a DMI override disables that path. Older nonzero revisions are matched against `config_table[]`; a DMI hit stores the flag in `acp_quirk_data` and returns it. The exported machine arrays then provide ACPI ID, driver name, quirk data, firmware name, and topology filename to higher-level ASoC/SOF matching code.

## Dependencies
The file depends on ACPI device properties, DMI matching, PCI IDs from the AMD SOF ACP header, and machine flag definitions from `mach-config.h`. It also depends on ASoC ACPI machine matching APIs.

## Integration Points
PCI/platform ACP drivers call `snd_amd_acp_find_config()` to decide which audio stack to instantiate. SOF and ASoC machine selection consumes the exported `snd_soc_acpi_mach` arrays to match codecs such as RT5682, RT1019, MAX98360, NAU8825, and ACP DMIC devices to firmware/topology pairs.

## Risks
DMI matching is inherently fragile and can route systems to the wrong stack if product strings change. ACP 7.0+ behavior depends on BIOS ACPI property quality except for explicit overrides. `acp_quirk_data` is a single static variable shared through machine `pdata`, so assumptions about one active matching context matter.

## Test and Build Signals
Build requires `CONFIG_SND_AMD_ACP_CONFIG` and ACPI/SOF headers. Runtime validation includes correct flag selection for known DMI systems, ACPI property parsing on ACP 7.0+ devices, and successful machine/topology selection for the exported ACPI match tables.
