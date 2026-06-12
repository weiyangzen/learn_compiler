# Research: sources/linux/fs/gfs2/dentry.c

## Purpose
Defines GFS2 dentry operations for cluster-aware dentry revalidation, filesystem-specific name hashing, and deleting dentries when iopen glocks are being demoted.

## Important APIs and Data Structures
- `gfs2_dops` installs `.d_revalidate`, `.d_hash`, and `.d_delete`.
- `gfs2_drevalidate()` checks whether a cached dentry still matches the directory entry on disk.
- `gfs2_dhash()` computes the on-disk GFS2 CRC32-based name hash.
- `gfs2_dentry_delete()` asks the dcache to drop dentries whose iopen glock is being demoted.

## Control Flow
Revalidation rejects RCU mode with `-ECHILD`, treats bad inodes as invalid, and skips disk validation for local/nolock mounts. For clustered mounts, it takes the parent directory glock shared unless already held, calls `gfs2_dir_check()`, and considers positive dentries valid on a successful match and negative dentries valid only when the name is still absent.

Hashing replaces the VFS hash with `gfs2_disk_hash()`. Delete returns true only for positive dentries whose inode has an initialized iopen holder and whose iopen glock has `GLF_DEMOTE` set.

## Dependencies
Depends on dcache/namei APIs, GFS2 directory lookup helpers, glock state, superblock lock-structure operations, and CRC32 hashing from `dir.h`.

## Integration Points
Installed as the dentry operation table for GFS2 dentries. It ties VFS lookup caching to cluster coherency through glocks and directory scans.

## Risks
Incorrect revalidation can expose stale cluster directory entries or drop valid cache entries too aggressively. RCU lookup cannot be satisfied because glock acquisition may sleep. Hashing must match directory on-disk hash semantics or lookups in exhash directories fail.

## Test and Build Signals
Runtime signals include correct lookup behavior after remote node renames/unlinks, negative dentry invalidation when a name appears, and dentry pruning during iopen glock demotion. Build signals include `gfs2_dir_check()` and glock flag APIs resolving.
