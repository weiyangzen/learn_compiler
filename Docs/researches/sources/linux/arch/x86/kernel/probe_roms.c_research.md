# Research: sources/linux/arch/x86/kernel/probe_roms.c

## Purpose
This file discovers legacy x86 ROM regions, reserves them in the resource tree, and provides helper APIs for mapping PCI option ROMs that live in those discovered legacy apertures.

## Important APIs/Data Structures
Static `struct resource` objects represent the system ROM, extension ROM, video ROM, and up to six adapter ROM windows. Exported helpers are `pci_map_biosrom()`, `pci_unmap_biosrom()`, `pci_biosrom_size()`, and the boot-time scanner `probe_roms()`.

## Control Flow
`probe_roms()` scans legacy ISA memory on 2 KiB boundaries. It validates ROMs with `romsignature()` and `romchecksum()`, reserves the first valid video ROM, always reserves the system ROM, optionally reserves the extension ROM, and then records each adapter ROM that passes signature/length/checksum tests. `find_oprom()` later walks the discovered adapter ROM resources, parses the PCI data structure, and matches vendor/device IDs or supported-device lists against the target PCI function.

## Dependencies
It depends on the resource tree, low-memory access helpers like `isa_bus_to_virt()`, fault-tolerant reads via `get_kernel_nofault()`, and PCI driver ID tables.

## Integration Points
`setup.c` invokes `x86_init.resources.probe_roms()` during early boot. Drivers needing BIOS ROM images use the exported map/size helpers instead of rescanning the legacy window themselves.

## Risks
This code lives in very old firmware territory. It assumes ROM headers follow historical conventions and is limited by the fixed-size adapter resource array. Fault-tolerant reads reduce crash risk, but incorrect firmware contents can still lead to missed or misidentified ROMs.

## Test/Build Signals
Successful reservations show up in the IOMEM tree, and option-ROM consumers can only map ROMs after `probe_roms()` populated the resource descriptors.
