# Research: sources/linux/fs/nfs/symlink.c

## Purpose
This file implements NFS symlink target retrieval and caching in the page cache. It provides the inode operations for NFS symlink inodes.

## Important APIs/data structures
- `nfs_symlink_inode_operations` exposes `.get_link`, `.getattr`, and `.setattr`.
- `nfs_get_link` is the VFS link target callback.
- `nfs_symlink_filler` fills folio zero with `NFS_PROTO(inode)->readlink`.
- The delayed call uses `page_put_link` to release the folio after pathname resolution.

## Control flow
For RCU pathwalk, `nfs_get_link` revalidates mapping state with `nfs_revalidate_mapping_rcu`, looks up folio zero, and returns `-ECHILD` if the data is not ready. For normal pathwalk, it revalidates the mapping and uses `read_cache_folio` with `nfs_symlink_filler` to fetch the symlink target. The filler issues READLINK into the page and marks the folio read-complete according to the RPC status.

## Dependencies
The file depends on VFS symlink operations, pagecache folio APIs, generic NFS revalidation helpers, and the protocol-specific `readlink` method in `NFS_PROTO(inode)`.

## Integration points
NFS inode creation assigns this operations table to symlink inodes. `proc.c` supplies the NFSv2 `readlink` implementation; other protocol versions provide their own through `nfs_rpc_ops`.

## Risks
RCU lookup cannot block, so uncached or stale symlink data must return `-ECHILD` for fallback. The implementation assumes the target fits in one page, matching NFS symlink handling expectations. Incorrect mapping revalidation would expose stale symlink targets.

## Test/build signals
Build coverage follows NFS client symlink support. Runtime signals include resolving cached and uncached symlinks, RCU pathwalk fallback, attribute revalidation of symlink inodes, and symlink target changes on the server.
