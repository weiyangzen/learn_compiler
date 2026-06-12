# Research: sources/linux/sound/soc/sof/intel/pci-apl.c

## Purpose
This file registers the SOF PCI driver for Apollo Lake/Broxton and Gemini Lake HDaudio devices. It provides per-SoC `sof_dev_desc` descriptors with machine tables, firmware/topology paths, IPC support, DSP-less mode support, and HDA ops wiring.

## Important APIs and Data Structures
- `bxt_desc` describes Broxton/Apollo Lake using `snd_soc_acpi_intel_bxt_machines`, `apl_chip_info`, and APL ops.
- `glk_desc` describes Gemini Lake using `snd_soc_acpi_intel_glk_machines`, `apl_chip_info`, and APL ops.
- `sof_pci_ids` maps `HDA_APL` and `HDA_GLK` PCI IDs to those descriptors.
- `snd_sof_pci_intel_apl_driver` uses `hda_pci_intel_probe`, `sof_pci_remove`, `sof_pci_shutdown`, and `sof_pci_pm`.

## Control Flow
When PCI matches one of the IDs, the kernel calls `hda_pci_intel_probe()`, which delegates to generic SOF PCI probe after driver-selection checks. The descriptor selects IPC3 by default but allows IPC4, provides AVS paths for IPC4 and SOF paths for IPC3, and registers HDA-specific ops/free behavior.

## Dependencies
The file depends on Linux PCI/module APIs, SOF PCI glue, HDA generic/common namespaces, APL chip/ops declarations from `hda.h`, and Intel ASoC ACPI machine tables.

## Integration Points
Generic HDA lifecycle in `hda.c` consumes these descriptors. Firmware and topology loaders use the descriptor path arrays. Machine selection uses the BXT/GLK ACPI tables. Module registration is through `module_pci_driver()`.

## Risks
Descriptor path mistakes can select the wrong firmware, library, or topology. IPC default/support masks must match platform firmware availability. Both descriptors share `apl_chip_info`; hardware differences are represented mostly through machine tables and file paths.

## Test and Build Signals
Build signals include PCI ID macros, APL ops symbols, and namespace imports. Runtime validation includes PCI modalias matching for APL/GLK, SOF driver-selection acceptance, firmware load for IPC3 and IPC4, nocodec topology selection, and suspend/resume through `sof_pci_pm`.
