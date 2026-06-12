# Research: sources/linux/fs/befs/endian.h

## Purpose
This header provides BeFS byte-order conversion helpers for scalar disk integer types and composite block-run/datastream structures.

## Important APIs/Data Structures
Important inline functions are `fs64_to_cpu`, `cpu_to_fs64`, `fs32_to_cpu`, `cpu_to_fs32`, `fs16_to_cpu`, `cpu_to_fs16`, `fsrun_to_cpu`, `cpu_to_fsrun`, and `fsds_to_cpu`.

## Control Flow
Each scalar helper checks `BEFS_SB(sb)->byte_order` and dispatches to little- or big-endian conversion. Composite helpers apply scalar conversions to each field of block runs and datastream direct/indirect ranges.

## Dependencies
It depends on `BEFS_SB(sb)->byte_order` being set by superblock loading, BeFS bitwise disk types from `befs_fs_types.h`, and architecture byteorder helpers.

## Integration Points
`super.c`, `inode.c`, `datastream.c`, `btree.c`, and `debug.c` use these helpers whenever reading or writing disk-format fields. The header is included at the end of `befs.h`.

## Risks
If byte order is unset or misdetected, every on-disk numeric field will be misread. Composite conversion must stay in sync with packed disk structure definitions. Since most code is read-only, CPU-to-disk helpers are less exercised but still must be correct.

## Test/Build Signals
Runtime signals include successful mount and directory reads on both little-endian and big-endian BeFS images. Build signals include sparse-compatible use of bitwise `fs*` types and no duplicate include issues.
