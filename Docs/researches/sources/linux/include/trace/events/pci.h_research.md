# Research: sources/linux/include/trace/events/pci.h

## Purpose
Defines the `pci` trace system for PCI hotplug and PCIe link events.

## Important APIs/Data Structures
`pci_hp_event` records slot or hotplug-event details. `pcie_link_event` records link-related values, using PCI register definitions from the UAPI header.

## Control Flow
PCI/hotplug/link-management paths emit events when slot state changes or link conditions are reported. Assignments snapshot bus/device/function-like identifiers and event/status values for printing.

## Dependencies
Includes `uapi/linux/pci_regs.h` and `linux/tracepoint.h`.

## Integration Points
PCI core and controller code can expose hotplug and link diagnostics under the `pci` namespace for troubleshooting enumeration and link-state problems.

## Risks
Tracepoints must be placed where PCI device/slot structures are valid. Link status values require PCIe register knowledge to interpret. Hotplug storms can generate repeated events.

## Test/Build Signals
Build validates PCI register constants and trace schemas. Runtime signals are events during PCI hotplug, link retraining, or controller-injected link changes.
