# Research: sources/linux/drivers/mtd/parsers/ofpart_linksys_ns.h

## Purpose
`ofpart_linksys_ns.h` declares the Linksys NS fixed-partitions post-parse hook used by the OF partition parser.

## Important APIs/Data Structures
- `linksys_ns_partitions_post_parse(struct mtd_info *mtd, struct mtd_partition *parts, int nr_parts)` is declared only under `CONFIG_MTD_OF_PARTS_LINKSYS_NS`.
- The include guard is `__OFPART_LINKSYS_NS_H`.

## Control Flow
This header contains no runtime control flow. It conditionally exposes a single function prototype.

## Dependencies
The including C file must already provide declarations for `struct mtd_info` and `struct mtd_partition`. The implementation is in `ofpart_linksys_ns.c`, and the guarded call site is in `ofpart_core.c`.

## Integration Points
It connects the optional Linksys NS quirk implementation to the generic fixed-partitions parser at compile time.

## Risks
There is no fallback stub when the Kconfig option is disabled, so references must remain guarded by `CONFIG_MTD_OF_PARTS_LINKSYS_NS`.

## Test/Build Signals
Build tests should include enabled and disabled Linksys NS quirk configurations to verify declarations and guarded references remain in sync.
