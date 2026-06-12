# Research: sources/linux/drivers/mtd/maps/uclinux.c

## Purpose
This file provides a generic uClinux MTD map for a ROMfs or RAM-backed filesystem image placed in directly mapped memory, normally immediately after the kernel BSS. It registers that image as a single `ROMfs` partition.

## Important APIs/Data Structures
`uclinux_ram_map` is the `map_info` whose name is `rom` when `CONFIG_MTD_ROM` is enabled and `ram` otherwise. `physaddr` is a module parameter overriding the default `__bss_stop` physical address. `uclinux_point()` implements direct mapping support for XIP/NOMMU users.

## Control Flow
`uclinux_mtd_init()` chooses the physical address, derives image size from the ROMfs header when not preset, sets a 32-bit bank width, converts physical to virtual with `phys_to_virt()`, initializes the map, probes with `map_rom` or `map_ram`, installs `_point`, and registers the single `ROMfs` partition. The function is registered with `device_initcall()` rather than module init.

## Dependencies
The code depends on architecture direct mapping, `__bss_stop`, page alignment, network-byte-order header length interpretation, and MTD map/partition APIs.

## Integration Points
The registered MTD device is intended for early boot/root filesystem use on uClinux systems. `_point` integrates with MTD direct mapping and mmap paths.

## Risks
The size is read from `phys + 8`, so an incorrect `physaddr` can produce a bogus mapping size. There is no cleanup function because it is an initcall-oriented boot mapping. The driver assumes the filesystem is directly mapped and contiguous.

## Test/Build Signals
Build requires MTD map support and architecture direct mapping helpers. Runtime success is the `uclinux[mtd]` probe log, successful `map_rom` or `map_ram` probe, and a `ROMfs` MTD partition.
