# Research: sources/linux/drivers/mtd/parsers/ofpart_bcm4908.h

## Purpose
`ofpart_bcm4908.h` declares the BCM4908 fixed-partition post-parse hook for use by the generic OF partition parser.

## Important APIs/Data Structures
- `bcm4908_partitions_post_parse(struct mtd_info *mtd, struct mtd_partition *parts, int nr_parts)` is declared only when `CONFIG_MTD_OF_PARTS_BCM4908` is enabled.
- The include guard is `__BCM4908_PARTITIONS_H`.

## Control Flow
There is no runtime control flow in this header. It conditionally exposes the post-parse function prototype to files that include it.

## Dependencies
The prototype depends on `struct mtd_info` and `struct mtd_partition` being visible through the including C file's headers. It is used by `ofpart_core.c` and implemented by `ofpart_bcm4908.c`.

## Integration Points
The header is the compile-time connection between the optional BCM4908 quirk implementation and the generic fixed-partitions parser.

## Risks
Because the declaration is hidden when the config option is disabled, callers must guard references with the same Kconfig condition. The header does not provide a stub, so unguarded use would fail to compile.

## Test/Build Signals
Build tests should cover both `CONFIG_MTD_OF_PARTS_BCM4908=y` and disabled configurations to confirm the guarded references in `ofpart_core.c` remain consistent.
