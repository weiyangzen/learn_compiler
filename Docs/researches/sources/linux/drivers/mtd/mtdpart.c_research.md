# Research: sources/linux/drivers/mtd/mtdpart.c

## Purpose
This file implements the MTD partitioning layer. It creates child `mtd_info` objects for partition definitions, registers and deletes partitions, manages partition parser registration, and invokes parser modules such as command-line and device-tree parsers.

## Important APIs/Data Structures
`allocate_partition()` builds a child MTD from a parent and `struct mtd_partition`, applying offsets, sizes, flags, erase geometry, parent linkage, OF node, and bad-block stats. Public functions include `mtd_add_partition()`, `mtd_del_partition()`, `add_mtd_partitions()`, `del_mtd_partitions()`, `parse_mtd_partitions()`, parser registration helpers, and `mtd_get_device_size()`. `part_parsers` and `part_parser_lock` track registered parser modules.

## Control Flow
Partition allocation resolves special offsets such as append, next-block alignment, retain, and full-size, logs the resulting range, truncates or disables invalid partitions while preserving ordering, computes child erasesize, and forces read-only flags when start/end alignment is unsafe. `add_mtd_partitions()` allocates each child, optionally hands it to virtual concat, links it under the parent, registers it with `add_mtd_device()`, adds the `offset` sysfs attribute, and recursively parses subpartitions. Deletion walks child partitions recursively, removes sysfs attributes, unlinks list nodes, and calls `del_mtd_device()`. Parser flow tries requested parser names, special-cases `ofpart`, autoloads parser modules, uses the first parser that returns partitions, then cleans up parser-owned partition arrays.

## Dependencies
The file depends on MTD core internals from `mtdcore.h`, OF/platform population, parser module loading, and optional virtual concat support. It uses public MTD helpers for bad-block/reserved-block checks and master-offset calculations.

## Integration Points
`mtdcore.c` invokes `parse_mtd_partitions()`, `add_mtd_partitions()`, and `del_mtd_partitions()` during MTD registration and removal. `mtdchar.c` calls `mtd_add_partition()` and `mtd_del_partition()` through the `BLKPG` ioctl. Parser modules register through `__register_mtd_parser()`.

## Risks
Partition lifetime is recursive and tied to device refcounts; deletion must hold the master partition mutex. Alignment handling can silently force partitions read-only. Parser ordering is significant because only the first successful parser is used. Virtual concat can consume child partitions before normal registration, which changes expected visibility.

## Test/Build Signals
This file is built into the core MTD object. Tests should cover fixed and parser-created partitions, special offset/size constants, out-of-range disabled partitions, alignment-induced read-only flags, subpartition parsing, parser registration/autoloading, DT `ofpart` parsing, `BLKPG` add/delete paths, and recursive deletion.
