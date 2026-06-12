# Research: sources/linux/include/linux/mtd/partitions.h

## Purpose
Defines MTD partition descriptors, parser interfaces, parser registration helpers, and dynamic add/delete partition APIs.

## Important APIs/data structures
`struct mtd_partition` names a partition and stores size, offset, mask/add flags, OOB layout, and optional devicetree node. Offset/size sentinels include `MTDPART_OFS_RETAIN`, `MTDPART_OFS_NXTBLK`, `MTDPART_OFS_APPEND`, and `MTDPART_SIZ_FULL`. `struct mtd_part_parser_data` passes parser context, `struct mtd_part_parser` registers parse/cleanup/name/of_match/module fields, and `struct mtd_partitions` returns parsed arrays. APIs register/deregister parsers and add/delete partitions.

Local declaration scan: 7 macros, 11 struct declarations, 0 enum declarations. Notable declarations include structs `mtd_partition`, `device_node`, `mtd_info`, `device_node`, `mtd_part_parser_data`, `mtd_part_parser`.

## Control flow
MTD registration invokes parser candidates, each parser returns partition descriptors, and MTD core creates partition `mtd_info` children. Dynamic APIs add or delete partitions after master registration.

## Dependencies
Includes `linux/types.h`, `linux/list.h`, `linux/err.h`, `linux/of.h`, and `linux/module.h`, with forward declarations for `struct mtd_info` and `struct device_node`. Direct include scan: `<linux/types.h>`.

## Integration points
Connects fixed tables, command-line parsers, devicetree parsers, and flash-specific partition scanners to MTD core registration.

## Risks
Offset sentinel semantics are subtle and can create overlapping or misaligned partitions. Parser cleanup ownership must match allocation behavior. Flag masks/additions can unintentionally change writability.

## Test/build signals
Build signals include parser modules. Runtime signals include expected partition names/sizes in sysfs or `/proc/mtd`, parser cleanup on unregister, and add/delete partition operations returning correct errors.
