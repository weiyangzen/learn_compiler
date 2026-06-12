# Research: sources/linux/fs/smb/client/cifs_fs_sb.h

## Purpose
This header defines CIFS mount flag bits and the `struct cifs_sb_info` per-superblock state used by the SMB client VFS integration.

## Important APIs/Data Structures
- `CIFS_MOUNT_*` flags encode mount options such as permission checks, server inode use, direct I/O, xattrs, special character remapping, POSIX paths/ACLs, byte-range locking behavior, cache modes, DFS disablement, handle-cache disablement, and shutdown state.
- `struct cifs_sb_info` contains tcon-link trees, mount flags, NLS table, parsed filesystem context, active count, delayed tlink pruning work, prepath, serverino autodisable state, and root dentry.

## Control Flow
This header does not implement control flow. Mount parsing and VFS code populate `struct cifs_sb_info`, set bits in `mnt_cifs_flags`, attach tcon links, and later use these flags in path conversion, caching, permission, inode, and DFS behavior.

## Dependencies
The structure depends on rbtree, list, spinlock, atomic, delayed work, RCU, NLS, backing-device headers, and CIFS-specific opaque types such as `tcon_link` and `smb3_fs_context`.

## Integration Points
Several researched files consume this state. `cached_dir.c` uses `root`, `prepath`, `tlink_tree`, and mount flags. `cifs_unicode.h` uses mount flags to select SFM or SFU character remapping. Other CIFS client code uses the mount flags to shape VFS and protocol behavior.

## Risks
Mount flags are packed into an atomic integer; new flags must avoid overflow and preserve bit uniqueness. Some flags mirror VFS-level state, such as POSIX ACLs, so inconsistencies can affect permission semantics. `prepath` and `root` availability are phase-dependent and must not be used before mount completion.

## Test/Build Signals
Build signals include inclusion across CIFS sources with no circular type problems. Runtime signals include mounts with combinations of `mapchars`, `mapposix`/SFM, `serverino`, DFS disabled, no handle cache, cache modes, prefix paths, and shutdown behavior.
