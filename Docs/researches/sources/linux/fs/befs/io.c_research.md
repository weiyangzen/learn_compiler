# Research: sources/linux/fs/befs/io.c

## Purpose
This file provides the low-level helper that reads a block by BeFS inode-address/block-run coordinates.

## Important APIs/Data Structures
The public function is `befs_bread_iaddr`. It takes a `befs_inode_addr`, validates the allocation group against `befs_sb_info::num_ags`, converts it with `iaddr2blockno`, and returns a `struct buffer_head`.

## Control Flow
The function logs entry, rejects allocation groups beyond the known maximum, computes the linear block number, calls `sb_bread`, and returns the buffer or `NULL` on error.

## Dependencies
It depends on buffer-head block I/O, BeFS address conversion, superblock geometry from `befs_sb_info`, and debug/error logging.

## Integration Points
`datastream.c` uses this helper after mapping a file block to a BeFS block run. Other callers can read metadata addressed by inode-style block runs.

## Risks
Only allocation group bounds are checked here; invalid `start`/`len` values can still produce bad block numbers if superblock geometry or datastream metadata is corrupt. Callers must release the returned buffer.

## Test/Build Signals
Runtime signals include successful reads of direct datastream blocks and logged failures for invalid allocation groups or unreadable blocks. Build signals include matching declaration in `io.h`.
