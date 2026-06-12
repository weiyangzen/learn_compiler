# Research: sources/linux/drivers/pci/hotplug/cpcihp_generic.c

## Purpose
`cpcihp_generic.c` is a generic CompactPCI hotplug controller driver for systems that expose the CompactPCI `#ENUM` signal as a bit in an I/O port register. It adapts that port-bit polling source to the CompactPCI hotplug core.

## Important APIs/Data Structures
Module parameters define all hardware binding: `bridge=<bus>:<slot>`, `first_slot`, `last_slot`, `port`, `enum_bit`, and `debug`. The driver stores parsed bridge bus/slot values, the subordinate hotplug bus, an `enum_mask`, `generic_hpc_ops`, and `generic_hpc`.

The only controller op implemented is `query_enum()`, which reads the configured I/O port with `inb_p()` and tests the configured bit.

## Control Flow
Module init logs the driver version, validates module parameters, requests the one-byte I/O port region, finds the configured bridge device in domain zero, verifies that it is a PCI bridge, and records its subordinate bus. It then initializes a `cpci_hp_controller` with `query_enum`, registers the controller, registers the configured slot range on the subordinate bus, and starts the CompactPCI core.

On failure after controller registration, it unregisters the bus and/or controller as needed. Module exit stops the CompactPCI core, unregisters the bus, unregisters the controller, and releases the I/O port region.

## Dependencies
The file depends on x86-style port I/O, PCI device lookup by domain/bus/slot, module parameters, and the CompactPCI hotplug core public APIs. Kconfig restricts it to `HOTPLUG_PCI_CPCI && X86`.

## Integration Points
It is a board-agnostic provider of `struct cpci_hp_controller` for `cpci_hotplug_core.c`. All slot state, PCI scanning, LED, and extraction handling are delegated to the shared CompactPCI core and PCI helper files.

## Risks
The init path leaks the requested I/O port region on some early failures after `request_region()` if bridge lookup or controller registration fails. The bridge lookup is hard-coded to PCI domain zero. The driver supports polling only, not IRQ mode, so hotplug latency is controlled by the core polling interval. Incorrect module parameters can point hotplug operations at the wrong bus or port.

## Test/Build Signals
Build signals include `CONFIG_HOTPLUG_PCI_CPCI_GENERIC` and x86 port I/O support. Runtime signals include successful parameter validation, successful I/O region request, valid bridge/subordinate bus discovery, controller and bus registration, `cpci_hp_polld` polling activity, and hotplug events when the configured `#ENUM` bit is asserted.
