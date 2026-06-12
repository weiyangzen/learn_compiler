# Research: sources/linux/sound/soc/sof/intel/pci-nvl.c

## Purpose
This file registers the SOF PCI driver for Nova Lake and Nova Lake-S HDaudio devices. It maps PCI IDs to NVL descriptors that use ACE4.0 chip data and PTL-derived operations through `sof_nvl_set_ops()`.

## Important APIs and Data Structures
- `sof_nvl_ops` is the module-local ops instance populated by `sof_nvl_ops_init()`.
- `nvl_desc` selects NVL machines, SoundWire alternate machines, `nvl_chip_info`, IPC4 paths, DSP-less mode, and on-demand boot.
- `nvl_s_desc` selects NVL-S firmware/library paths and `nvl_s_chip_info`.
- `sof_pci_ids` maps `HDA_NVL` and `HDA_NVL_S`.

## Control Flow
PCI match selects NVL or NVL-S, then generic HDA PCI probe and descriptor ops init run. The ops init delegates to NVL, which delegates to PTL. Firmware loading is IPC4-only and may be deferred because on-demand DSP boot is enabled.

## Dependencies
The file depends on `nvl.h`, NVL chip descriptors, HDA generic/common namespaces, SOF PCI glue, Linux PCI/module APIs, and Intel NVL ACPI machine tables.

## Integration Points
`nvl.c` implements the ops initializer and descriptors. `hda.c` handles the generic HDA lifecycle and machine selection. Firmware loaders use separate NVL and NVL-S paths while topology uses the shared IPC4 topology path.

## Risks
The in-file comment labels `sof_nvl_ops` as PantherLake ops, which is likely copy-forward wording and may confuse maintenance. NVL behavior follows PTL ops indirectly, so PTL changes can affect NVL. On-demand DSP boot and IPC4-only support require careful runtime testing beyond probe success.

## Test and Build Signals
Build validation covers NVL symbols and PCI IDs. Runtime validation includes both NVL and NVL-S PCI matching, IPC4 firmware path selection, on-demand boot, SoundWire alternate machines, DSP-less mode, and suspend/resume.
