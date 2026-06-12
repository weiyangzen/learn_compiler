# Research: sources/linux/drivers/mtd/maps/impa7.c

## Purpose
`impa7.c` maps the two NOR flash banks on implementa impA7 boards.

## Important APIs/Data Structures
`impa7_map[2]` describes two 8 MiB, 32-bit banks at fixed physical addresses. `impa7_mtd[2]` stores probed MTD devices. `partitions` defines a single `FileSystem` partition per bank. `rom_probe_types` currently contains only `jedec_probe`.

## Control Flow
Init iterates both banks, ioremaps each physical window, initializes simple map methods, probes with JEDEC, and registers the fixed partition if a device is found. Failed banks are unmapped. The module succeeds if at least one bank is discovered. Cleanup unregisters and destroys each discovered MTD and unmaps its aperture.

## Dependencies
The driver depends on ARM hardware, JEDEC probing, MTD partition registration, MMIO mapping, and `simple_map_init()`.

## Integration Points
Each bank becomes an independent MTD device with the same single-partition layout. The map names and partition names are hard-coded.

## Risks
Failure in the second bank after mapping the first can return without unwinding the first during init error paths. Fixed addresses and sizes require exact board matching. Only JEDEC probing is attempted, so CFI-compatible but non-JEDEC configurations would not be detected.

## Test/Build Signals
Build is controlled by `CONFIG_MTD_IMPA7`. Runtime messages show probing address/size, ioremap failure, and whether any devices were found.
