# Research: sources/linux/sound/soc/sof/intel/pci-tgl.c

## Purpose
This file is the PCI binding table for Intel Tiger Lake generation SOF HDA platforms and related Elkhart Lake, Alder Lake, and Raptor Lake variants. It maps PCI device IDs to `sof_dev_desc` descriptors that tell the generic SOF PCI/HDA probe code which firmware, topology, machine tables, chip descriptor, and DSP ops to use.

## Important APIs/data structures
The central data structures are the static `struct sof_dev_desc` instances: `tgl_desc`, `tglh_desc`, `ehl_desc`, `adls_desc`, `adl_desc`, `adln_desc`, `rpls_desc`, and `rpl_desc`. Each descriptor selects ACPI machine arrays, SoundWire alternative machine arrays where supported, IPC support masks, default IPC type, firmware and topology paths, no-codec topology, `sof_tgl_ops`, `sof_tgl_ops_init`, and `hda_ops_free`. `sof_pci_ids` binds Intel HDA PCI IDs to those descriptors.

## Control flow
Module load registers `snd_sof_pci_intel_tgl_driver` through `module_pci_driver()`. During device match, the PCI core provides the descriptor from `sof_pci_ids`; `hda_pci_intel_probe` consumes it, initializes HDA/SOF resources, and later calls the Tiger Lake ops initializer. Removal and shutdown route to `sof_pci_remove` and `sof_pci_shutdown`.

## Dependencies
The file depends on Linux PCI/module headers, SOF PCI support in `../sof-pci-dev.h`, common SOF ops in `../ops.h`, ACPI machine match tables, and Intel HDA platform declarations from `hda.h`. The chip descriptors and ops referenced here are defined in the Intel HDA platform files such as `tgl.c`.

## Integration points
It integrates platform identification with the broader SOF PCI driver. The descriptor fields select IPC3 or IPC4 firmware layouts, topology directories, DSP-less HDA support, runtime PM through `sof_pci_pm`, and platform-specific HDA DSP behavior through `sof_tgl_ops`.

## Risks
Incorrect descriptor-to-PCI-ID mapping can load the wrong firmware or topology. Firmware path differences between IPC3 and IPC4 must stay aligned with linux-firmware packaging. The file defaults all devices to IPC3 while advertising IPC4 support, so policy changes elsewhere must not assume IPC4 is the default. Descriptor reuse, such as using `tgl_chip_info` for some ADL/RPL variants, is intentional but fragile if hardware diverges.

## Test/build signals
Build coverage comes from compiling the SOF Intel PCI/HDA modules with the relevant Kconfig options. Runtime signals include successful PCI probe, selected machine driver, loaded firmware filename such as `sof-tgl.ri` or `sof-rpl.ri`, topology load success, and absence of HDA/SoundWire probe errors.
