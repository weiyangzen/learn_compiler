# Research: sources/linux/fs/befs/datastream.c

## Purpose
This file maps BeFS file datastream logical blocks to physical block runs, reads datastream data, reads long symlink contents, and estimates block usage.

## Important APIs/Data Structures
Public APIs are `befs_read_datastream`, `befs_fblock2brun`, `befs_read_lsymlink`, `befs_count_blocks`, and `BAD_IADDR`. Private helpers handle direct, indirect, and double-indirect block-run lookup. Core data structures are `befs_data_stream`, `befs_block_run`, and disk block-run arrays.

## Control Flow
`befs_fblock2brun` converts a file block to a byte position and dispatches to direct, indirect, or double-indirect lookup based on max range fields. Direct lookup linearly scans the twelve direct runs. Indirect lookup reads each indirect block and scans its array of disk block runs. Double-indirect lookup calculates the double-indirect and indirect indexes directly, reads the needed mapping blocks, and adjusts the returned run by the block offset. `befs_read_datastream` then reads the mapped block; `befs_read_lsymlink` loops over stream blocks into a caller buffer.

## Dependencies
It depends on BeFS block geometry from `befs_sb_info`, endian helpers, low-level reads from `io.c`/`sb_bread`, and buffer-head lifetime management.

## Integration Points
`linuxvfs.c` uses these functions for file block mapping and long symlink reads. `btree.c` uses `befs_read_datastream` to read B+tree superblocks and nodes from directory datastreams.

## Risks
Block-run metadata from disk is trusted heavily after basic range selection. The double-indirect index math is subtle and comments note uncertainty around `BEFS_DBLINDIR_BRUN_LEN` units. Partial long-symlink reads return bytes read, so callers must enforce exact-length success.

## Test/Build Signals
Runtime signals include correct reads from files using direct, indirect, and double-indirect extents; long symlink resolution; and correct `i_blocks` values. Build signals are prototype agreement with `datastream.h`.
