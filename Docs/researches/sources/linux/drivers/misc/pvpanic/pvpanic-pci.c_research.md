# Research: sources/linux/drivers/misc/pvpanic/pvpanic-pci.c

## Purpose
Implements the PCI front-end for QEMU/Red Hat pvpanic devices and delegates event handling to the common pvpanic core.

## Important APIs/Data Structures
Defines `pvpanic_pci_probe()`, PCI ID table entry for Red Hat device ID `0x0011`, and `struct pci_driver pvpanic_pci_driver`. The driver exposes `pvpanic_dev_groups`.

## Control Flow
Probe uses managed PCI enablement, maps BAR0 with `pcim_iomap()`, and passes the base address to `devm_pvpanic_probe()`. Managed resources handle cleanup.

## Dependencies
Depends on PCI core, managed PCI helpers, and the common pvpanic API in `pvpanic.h`.

## Integration Points
The PCI transport shares sysfs and panic/shutdown behavior with the MMIO transport through `pvpanic.c`.

## Risks
The code assumes BAR0 contains the pvpanic register. If firmware presents unexpected BAR layout, probe fails or writes the wrong register.

## Test/Build Signals
Build should emit a PCI modalias for the Red Hat pvpanic device. Runtime tests should confirm BAR mapping, sysfs capability/events, and event delivery during panic/shutdown paths.
