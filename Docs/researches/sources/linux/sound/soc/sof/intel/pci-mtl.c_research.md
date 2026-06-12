# Research: sources/linux/sound/soc/sof/intel/pci-mtl.c

## Purpose
This file registers the SOF PCI driver for Meteor Lake and Arrow Lake HDaudio devices. It provides descriptors for MTL, ARL, and ARL-S, all using IPC4 HDA support with platform-specific firmware paths and chip info.

## Important APIs and Data Structures
- `sof_mtl_ops` is the module-local ops instance initialized by `sof_mtl_ops_init()`.
- `mtl_desc` selects MTL machines, `mtl_chip_info`, and `sof-mtl.ri`.
- `arl_desc` selects ARL machines, `mtl_chip_info`, and `sof-arl.ri`.
- `arl_s_desc` selects ARL-S paths and `arl_s_chip_info`.
- `sof_pci_ids` maps `HDA_MTL`, `HDA_ARL_S`, and `HDA_ARL`.

## Control Flow
PCI matching selects a descriptor and calls the common HDA PCI probe. Ops init invokes `sof_mtl_set_ops()` to install ACE IPC4 callbacks. The descriptor sets IPC4 as the only supported/default IPC, enables DSP-less HDA mode, and provides firmware/library/topology paths for each platform variant.

## Dependencies
The file depends on `mtl.h`, MTL ops/chip descriptors, HDA generic/common namespaces, SOF PCI glue, Linux PCI/module APIs, and Intel MTL/ARL ACPI machine tables.

## Integration Points
`mtl.c` provides the ops and chip descriptors. Generic HDA code handles PCI probe, stream setup, SoundWire machine selection, and IRQ dispatch. The firmware and topology paths are consumed by SOF firmware loading.

## Risks
ARL reuses `mtl_chip_info` while ARL-S uses a separate descriptor; ID ordering and chip assignment must remain correct. IPC4-only paths require matching firmware packages. Shared `sof_mtl_ops` is initialized per probed device, so assumptions about one platform per module instance should remain valid.

## Test and Build Signals
Build validates MTL symbols and ACPI machine tables. Runtime validation should cover MTL, ARL, and ARL-S PCI IDs, IPC4 firmware load from the correct path, SoundWire alternate machine matching, DSP-less mode, and PM callbacks.
