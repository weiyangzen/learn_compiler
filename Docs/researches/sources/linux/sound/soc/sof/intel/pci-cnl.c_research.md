# Research: sources/linux/sound/soc/sof/intel/pci-cnl.c

## Purpose
This file registers the SOF PCI driver for Cannon Lake, Coffee Lake, and Comet Lake HDaudio devices. It defines descriptors that map those PCI IDs to CNL chip info, machine tables, SoundWire alternate tables, and firmware/topology paths.

## Important APIs and Data Structures
- `cnl_desc`, `cfl_desc`, and `cml_desc` are `sof_dev_desc` instances for CNL, CFL, and CML variants.
- Each descriptor uses `cnl_chip_info`, `sof_cnl_ops`, `sof_cnl_ops_init`, and `hda_ops_free`.
- `sof_pci_ids` maps low-power, H, and S PCI IDs to the right descriptor.
- The PCI driver uses generic HDA probe/remove/shutdown and SOF PCI PM.

## Control Flow
PCI match selects a descriptor, then `hda_pci_intel_probe()` confirms SOF should bind and calls the common SOF PCI probe. The descriptor supports IPC3 and IPC4 with IPC3 default, uses SOF firmware paths for IPC3 and AVS paths for IPC4, and exposes alternate SoundWire machine tables for compatible platforms.

## Dependencies
The file depends on CNL ops/chip declarations, HDA generic/common namespaces, SOF PCI glue, Linux PCI/module APIs, and Intel ACPI machine tables for CNL/CFL/CML and SoundWire variants.

## Integration Points
`hda.c` uses descriptor machine tables during `hda_machine_select()`, including alternate SoundWire matching. Firmware/topology loaders consume the platform-specific filenames such as `sof-cnl.ri`, `sof-cfl.ri`, and `sof-cml.ri`.

## Risks
Multiple related SoCs share `cnl_chip_info`, so descriptor-level machine tables and firmware filenames must carry platform differences. Incorrect alternate-machine linkage can break SoundWire systems. IPC4 library and topology paths must match installed firmware packaging.

## Test and Build Signals
Build validates CNL symbols and ACPI table names. Runtime validation should cover each PCI ID family, IPC3 default firmware load, optional IPC4 AVS firmware load, SoundWire machine selection, DSP-less HDA mode, and system PM.
