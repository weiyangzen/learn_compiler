# Research: sources/linux/drivers/mfd/cs5535-mfd.c

## Purpose

This file is the PCI MFD core driver for CS5535 and CS5536 southbridge ISA devices. The southbridge exposes several subdevices through fixed PCI BAR ordering, and this driver converts those BAR windows into platform MFD children for SMBus, GPIO, MFGPT, power management, and OLPC-specific ACPI functions.

## Important APIs/Data Structures

- `enum cs5535_mfd_bars` names the hard-coded BAR indices: SMB at 0, GPIO at 1, MFGPT at 2, PMS at 4, ACPI at 5, with `NR_BARS` sizing the resource array.
- `cs5535_mfd_resources[NR_BARS]` stores one `struct resource` per BAR and is shared by the MFD cell definitions.
- `cs5535_mfd_cells[]` declares generic child devices: `"cs5535-smb"`, `"cs5535-gpio"`, `"cs5535-mfgpt"`, and `"cs5535-pms"`.
- `cs5535_olpc_mfd_cells[]` declares OLPC-only ACPI children: `"olpc-xo1-pm-acpi"` and `"olpc-xo1-sci-acpi"`.
- `cs5535_mfd_probe()` enables the PCI device, records BAR resources, requests required regions, and registers MFD children.
- `cs5535_mfd_remove()` removes children, releases requested regions, and disables the PCI device.
- `cs5535_mfd_pci_tbl[]` binds National Semiconductor CS5535 ISA and AMD CS5536 ISA PCI IDs.

## Control Flow

Probe starts with `pci_enable_device()`. It then iterates over all BAR indices, fills `cs5535_mfd_resources[]` with IO resource flags and PCI resource start/end values, and requests the PMS BAR. The generic MFD children are registered with `mfd_add_devices()`. If `machine_is_olpc()` is true, probe also requests the ACPI BAR and registers the two OLPC ACPI child devices. Error handling unwinds in reverse order: OLPC ACPI region, MFD children, PMS region, then PCI enablement. Remove follows the same ownership model by removing devices, conditionally releasing ACPI, releasing PMS, and disabling PCI.

## Dependencies

The driver depends on PCI APIs from `<linux/pci.h>`, MFD core APIs from `<linux/mfd/core.h>`, module helpers, kernel logging, and `machine_is_olpc()` from `<asm/olpc.h>`. It assumes the CS553x specification's BAR ordering is stable and that the child drivers understand the platform device names and single-resource IO windows passed through each `mfd_cell`.

## Integration Points

This driver is the parent for CS5535/CS5536 southbridge function drivers. The child names are the binding contract to separate platform drivers for SMBus, GPIO, MFGPT timers, PMS, and OLPC ACPI/SCI support. The PCI device table integrates with PCI module autoloading, while `module_pci_driver()` wires probe and remove into the PCI driver core.

## Risks

Only PMS and OLPC ACPI BARs are explicitly requested by this parent, even though resources are supplied for SMB, GPIO, and MFGPT. That reflects the existing ownership split but means child drivers must avoid conflicting resource assumptions. The global static resource array is mutated during probe, so the implementation assumes effectively one matching parent instance. Probe logs the number of generic devices only, not the optional OLPC devices, which can make runtime registration counts slightly misleading. Invalid or absent BAR values would still be copied into child resources unless PCI core setup or child probing catches them.

## Test/Build Signals

Build signals are successful compilation with PCI, MFD core, and OLPC architecture helpers available. Runtime signals include the PCI driver binding to CS5535 or CS5536 ISA IDs, successful registration of four generic MFD children, absence of PMS or ACPI request failures, and child platform drivers receiving the expected IO resources. On OLPC hardware, two additional ACPI child devices should be added and removed cleanly.
