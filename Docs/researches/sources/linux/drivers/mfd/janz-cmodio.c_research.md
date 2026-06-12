# Research: sources/linux/drivers/mfd/janz-cmodio.c

## Purpose
This PCI MFD driver supports Janz CMOD-IO MODULbus carrier boards. It uses module parameters to describe installed MODULbus modules and registers each as an MFD child with MODULbus, PLX control, and IRQ resources.

## Important APIs/Data Structures
`struct cmodio_device` stores the parent PCI device, mapped control registers, hex switch value, child MFD cells, resources, and per-module platform data. `modules[]` and `num_modules` are module parameters controlling which subdevices are created.

## Control Flow
Probe allocates state, enables PCI, requests regions, maps BAR4 control registers, reads the board hex switch, creates a sysfs attribute, disables all interrupt lines, probes configured modules, and calls `mfd_add_devices()`. Each subdevice receives BAR3 MODULbus window, BAR4 control window, and shared IRQ offset resource.

## Dependencies
It depends on PCI, MFD core, Janz platform data definitions, sysfs, MMIO accessors, and module parameters.

## Integration Points
Child names are supplied by the `modules=` parameter, allowing board-specific module drivers to bind. The `modulbus_number` sysfs file exposes the carrier hex switch.

## Risks
No children are created unless module parameters are supplied, causing `-ENODEV`. Device IDs are allocated from a global counter and must remain unique across module instances.

## Test/Build Signals
Runtime signals include successful PLX/Janz PCI ID match, populated `modulbus_number`, disabled interrupt lines before child probe, and child devices matching requested module names.
