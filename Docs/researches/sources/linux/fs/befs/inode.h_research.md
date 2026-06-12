# Research: sources/linux/fs/befs/inode.h

## Purpose
This header declares the BeFS raw inode validation function.

## Important APIs/Data Structures
The single API is `befs_check_inode(struct super_block *sb, befs_inode *raw_inode, befs_blocknr_t inode)`.

## Control Flow
There is no executable control flow. The header exposes validation implemented in `inode.c`.

## Dependencies
It depends on BeFS disk inode and block-number types and Linux `struct super_block` being defined by includers.

## Integration Points
`linuxvfs.c` includes this header and calls `befs_check_inode` during `befs_iget`.

## Risks
The small API surface means callers must know that non-`BEFS_OK` return values are fatal for inode construction. Header-level include guards are absent, so duplicate inclusion relies on current include patterns.

## Test/Build Signals
Build signals are prototype agreement and no duplicate declaration conflicts. Runtime validation behavior is covered through `befs_iget`.
