# Research: sources/linux/fs/isofs/export.c

## Purpose
This file implements NFS export support for isofs. Because isofs uses `iget5_locked` with block/offset identity rather than ordinary inode numbers, it provides custom file-handle encode/decode and parent lookup operations.

## Important APIs and Data Structures
The exported object is `isofs_export_ops`. Internal helpers include `isofs_export_iget`, `isofs_export_get_parent`, `isofs_export_encode_fh`, `isofs_fh_to_dentry`, and `isofs_fh_to_parent`. `struct isofs_fid` encodes block, offset, generation, and optional parent block/offset/generation fields.

## Control Flow
Encoding stores the inode's normalized `i_iget5_block` and `i_iget5_offset` plus generation, and optionally parent identity. Decoding validates handle length/type and calls `isofs_export_iget`, which rejects invalid blocks, reads the inode with `isofs_iget`, checks generation when present, and obtains an alias dentry. Parent lookup assumes the child is a normalized directory, reads the block containing `.`, finds the second entry `..`, normalizes its block/offset, and returns that inode alias.

## Dependencies
The file depends on `isofs.h`, exportfs/VFS dentry helpers, ISO directory records, and normalized directory identity maintained by `isofs_normalize_block_and_offset`.

## Integration Points
`inode.c` sets `s->s_export_op = &isofs_export_ops` during mount. NFS export code calls these operations for file-handle conversion and parent traversal.

## Risks
File handles are size-constrained, especially for NFSv2, so the code packs offsets into 16-bit fields. Parent lookup depends on directory normalization and valid `..` records. Corrupt media or generation mismatches correctly return stale or access errors.

## Test and Build Signals
Export tests should cover file-handle encode/decode for files and directories, parent lookup from exported directories, generation mismatch, invalid blocks, and NFSv2 handle length limits.
