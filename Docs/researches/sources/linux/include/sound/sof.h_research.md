# Research: sources/linux/include/sound/sof.h

## Purpose
Defines public SOF platform-data and device-description contracts shared between SOF platform drivers, machine drivers, and PCI/ACPI discovery glue.

## Important APIs/Data Structures
- Structures: `snd_sof_dsp_ops`, `snd_sof_dev`, `sof_loadable_file_profile`, `snd_sof_pdata`, `device`, `platform_device`, `sof_dev_desc`, `snd_soc_acpi_mach`, `snd_sof_of_mach`.
- Enums: `sof_fw_state`, `sof_dsp_power_states`, `sof_ipc_type`.
- Functions/helpers: `sof_dai_get_mclk`, `sof_dai_get_bclk`, `sof_dai_get_tdm_slots`.
- Key macros/constants include `__INCLUDE_SOUND_SOF_H`.

## Control Flow
Probe code selects a `sof_dev_desc`, fills `snd_sof_pdata` with firmware/topology paths, IPC type, machine descriptor, and platform private data, then hands it to the SOF core. Firmware state and DSP power-state enums describe the lifecycle transitions observed during boot, suspend, and removal.

## Dependencies
Direct includes: `<linux/pci.h>`, `<sound/soc.h>`, `<sound/soc-acpi.h>`.

## Integration Points
Connects SOF with PCI devices, ASoC machine descriptors, ACPI machine matching, DMI quirks, firmware/profile selection, and DAI clock helpers exposed to machine drivers.

## Risks
Most structures are firmware/host ABI payloads, so field order, integer width, padding, and command-bit definitions must remain stable across kernel and firmware builds. Many cross-referenced structures make partial updates risky unless all constructors/parsers are updated together.

## Test/Build Signals
Build signals are compile coverage of SOF host drivers and any firmware/topology ABI users. Runtime signals include successful firmware boot, topology load, IPC command/reply exchange, suspend/resume, stream start/stop, and trace/debug output matching the declared payloads.
