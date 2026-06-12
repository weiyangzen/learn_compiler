# Research: sources/linux/fs/befs/inode.c

## Purpose
This file validates raw BeFS inode records before the VFS inode loader trusts them.

## Important APIs/Data Structures
The public function is `befs_check_inode`. It inspects `befs_inode` fields `magic1`, `inode_num`, and `flags`, using `BEFS_INODE_MAGIC1`, `BEFS_INODE_IN_USE`, `fs32_to_cpu`, `fsrun_to_cpu`, and `iaddr2blockno`.

## Control Flow
The function converts the inode magic, self-address, and flags from disk format. It rejects bad magic, mismatch between the expected block number and the inode's embedded disk address, and inodes not marked in use. Success returns `BEFS_OK`; failures log errors and return `BEFS_BAD_INODE`.

## Dependencies
It depends on shared BeFS headers, endian conversion helpers, superblock allocation-group settings, and debug/error logging.

## Integration Points
`linuxvfs.c` calls `befs_check_inode` inside `befs_iget` after reading the inode block and before populating VFS fields. Failure causes `iget_failed`-style cleanup via the caller's error path.

## Risks
The validation is minimal and does not fully verify datastream bounds, mode, uid/gid, or parent fields. It assumes superblock address geometry is already trustworthy.

## Test/Build Signals
Runtime signals include rejecting corrupted inode magic, stale inode self-addresses, and free inode records. Build signals are matching declaration in `inode.h` and linkage into `befs.o`.
