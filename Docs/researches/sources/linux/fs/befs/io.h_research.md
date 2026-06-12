# Research: sources/linux/fs/befs/io.h

## Purpose
This header declares BeFS low-level block-run read support.

## Important APIs/Data Structures
The single declared API is `befs_bread_iaddr(struct super_block *sb, befs_inode_addr iaddr)`, returning a `struct buffer_head *`.

## Control Flow
There is no control flow. The implementation lives in `io.c`.

## Dependencies
It depends on BeFS inode-address types and VFS/block-buffer types being visible to includers.

## Integration Points
`datastream.c` includes this header to read physical blocks after file block mapping. The function is linked into the composite BeFS object by the Makefile.

## Risks
Callers must check for `NULL` and release successful buffers with `brelse`. The header has no include guard, so current usage must avoid conflicting repeated definitions.

## Test/Build Signals
Build signals include successful prototype matching with `io.c`. Runtime signals are observed through datastream and B+tree reads.
