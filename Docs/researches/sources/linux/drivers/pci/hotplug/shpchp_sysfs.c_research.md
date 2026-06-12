# Research: sources/linux/drivers/pci/hotplug/shpchp_sysfs.c

## Purpose
This file exposes a diagnostic sysfs attribute for SHPC controllers that reports free resources below the controller bridge.

## Important APIs and Data Structures
The internal public functions are `shpchp_create_ctrl_files()` and `shpchp_remove_ctrl_files()`. The file defines a read-only device attribute `ctrl` and uses the controller bridge's subordinate `struct pci_bus` and resource lists.

## Control Flow
`show_ctrl()` prints free non-prefetchable memory, prefetchable memory, I/O resources, and a free bus-number range. It walks bus resources with `pci_bus_for_each_resource()` and scans bus numbers until it finds an unallocated number. Creation and removal attach or detach the `ctrl` file from `ctrl->pci_dev->dev`.

## Dependencies
It depends on PCI device and resource APIs, sysfs device attributes, and `shpchp.h` for the controller type.

## Integration Points
`shpchp_core.c` creates the file after slot initialization and removes it during driver removal. The file is diagnostic and does not drive hotplug control flow.

## Risks
The resource report is a snapshot and can race with concurrent PCI rescans. Bus-number reporting only reports the first free range start and length to the subordinate bus end, not fragmented availability.

## Test and Build Signals
Runtime signals include the presence of the `ctrl` attribute on managed SHPC bridge devices and readable resource sections that match the subordinate bus resources.
