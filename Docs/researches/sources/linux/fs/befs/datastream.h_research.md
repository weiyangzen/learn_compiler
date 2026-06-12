# Research: sources/linux/fs/befs/datastream.h

## Purpose
This header declares BeFS datastream APIs for mapping file logical positions to disk block runs, reading stream data, reading long symlinks, and counting blocks.

## Important APIs/Data Structures
Declared APIs are `befs_read_datastream`, `befs_fblock2brun`, `befs_read_lsymlink`, and `befs_count_blocks`. It also declares `extern const befs_inode_addr BAD_IADDR`.

## Control Flow
No control flow exists in the header. It provides the interface that hides direct, indirect, and double-indirect datastream mapping details implemented in `datastream.c`.

## Dependencies
It depends on `struct super_block`, `struct buffer_head`, `befs_data_stream`, `befs_block_run`, `befs_inode_addr`, and BeFS block-number types from shared headers.

## Integration Points
`linuxvfs.c` calls these functions for address-space block mapping and long symlink folio reads. `btree.c` reads B+tree nodes through `befs_read_datastream`.

## Risks
Callers must release returned `buffer_head` objects and must treat partial long-symlink reads as failure. `BAD_IADDR` is a sentinel and should not be confused with a valid allocation-group zero block run.

## Test/Build Signals
Build signals are prototype agreement with `datastream.c`. Runtime signals include regular file reads, directory B+tree reads, and long symlink resolution mapping expected blocks.
