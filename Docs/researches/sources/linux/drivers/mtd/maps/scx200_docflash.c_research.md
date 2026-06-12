# Research: sources/linux/drivers/mtd/maps/scx200_docflash.c

## Purpose
This file maps flash attached through National Semiconductor SCx200 DOCCS decode logic. It can either probe an existing BIOS-provided DOCCS mapping or allocate/program a new mapping, then expose fixed boot, BIOS, filesystem, and high-BIOS partitions.

## Important APIs/Data Structures
Module parameters control behavior: `probe`, `size`, `width`, and `flashtype`. `docmem` is the claimed memory resource, `scx200_docflash_map` is the map descriptor, and `partition_info[]` contains four partitions with the filesystem and high-BIOS offsets computed after probing actual flash size.

## Control Flow
`init_scx200_docflash()` locates the SCx200 bridge and configuration block. In probe mode it validates existing DOCCS base/control registers and derives size/width. Otherwise it validates module parameters, allocates an ISA memory range, programs DOCCS base/control, and updates PMR bus width. It then initializes the map, ioremaps it, runs the configured map probe, computes trailing partition sizes, and registers partitions. Cleanup unregisters, destroys the map, unmaps memory, and releases `docmem`.

## Dependencies
The driver depends on PCI access to the SCx200 bridge, SCx200 configuration helpers, x86 I/O port access, MTD map probing, and partition registration.

## Integration Points
It is a module init/exit driver with parameters rather than device-tree or platform data. The MTD partition registration connects the fixed DOCCS layout to MTD char/block consumers.

## Risks
The file programs chipset decode registers and PMR width bits, so wrong parameters can expose or corrupt the wrong physical range. Size must be a power of two, and width must be 8 or 16. Partition calculations assume the flash is large enough for all fixed regions.

## Test/Build Signals
Build needs SCx200, PCI, and MTD map support. Runtime signals are DOCCS base/control logs, mapped resource logging, successful probe by `flashtype`, and four partition entries.
