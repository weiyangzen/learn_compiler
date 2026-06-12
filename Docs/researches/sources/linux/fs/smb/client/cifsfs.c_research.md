# Research: sources/linux/fs/smb/client/cifsfs.c

## Purpose

`cifsfs.c` is the CIFS/SMB client module spine. It defines module parameters and globals, registers the `cifs` and `smb3` filesystems, initializes memory pools/workqueues/key services, owns superblock operations, exports VFS inode/file operation tables, and provides high-level mount, root, statfs, copy/remap, lease, inode allocation, and module init/exit control.

## Important APIs/Data Structures

- Filesystem types: `cifs_fs_type` and `smb3_fs_type`.
- Operation tables: `cifs_super_ops`, `cifs_dir_inode_ops`, `cifs_file_inode_ops`, `cifs_symlink_inode_ops`, `cifs_file_ops`, strict/direct/nobrl file variants, and `cifs_dir_ops`.
- Global module knobs include `CIFSMaxBufSize`, `cifs_min_rcv`, `cifs_min_small`, `cifs_max_pending`, `dir_cache_timeout`, `enable_oplocks`, `enable_gcm_256`, `require_gcm_256`, `enable_negotiate_signing`, and `disable_legacy_dialects`.
- Global workqueues include `cifsiod_wq`, `decrypt_wq`, `fileinfo_put_wq`, `cifsoplockd_wq`, `deferredclose_wq`, `serverclose_wq`, and `cfid_put_wq`.
- Memory facilities include the CIFS inode slab, request/small-request mempools, MID mempool, and netfs IO request/subrequest pools.
- Public functions include `cifs_sb_active`, `cifs_sb_deactive`, `cifs_smb3_do_mount`, `cifs_get_link`, and `cifs_file_copychunk_range`.

## Control Flow

- `init_cifs()` initializes error mapping, proc/debug state, global counters, random lock secret, workqueues, inode/netfs/MID/request caches, optional DFS/SPNEGO/SWN services, idmapping, and then registers both filesystems. Its failure labels unwind each initialized stage in reverse order.
- `exit_cifs()` unregisters filesystems, releases automount/idmap/upcall services, destroys caches/workqueues, and cleans proc state.
- Mount flow enters `cifs_smb3_do_mount()`: duplicate the fs context, set up the CIFS superblock context, establish network/session/tcon state through `cifs_mount()`, find or create a VFS superblock with `sget()`, call `cifs_read_super()` for new superblocks, and resolve prefix root dentries through `cifs_get_root()`.
- `cifs_read_super()` configures POSIX ACL flags, readonly snapshot state, max file size, timestamp granularity/range, xattr handlers, backing-device readahead, root inode, dentry operations, and optional export operations.
- File operation paths dispatch through local wrappers for permission checking, fallocate, llseek, leases, copy file range, remap/clone, and directory fsync.
- Server-side copy/remap flows flush dirty source/destination cache state, handle EOF expansion, invalidate destination pages/fscache, call dialect `copychunk_range` or `duplicate_extents`, and adjust inode sizes/zero points.

## Dependencies

- Includes core VFS, module, memory, workqueue, netfs, fscache, IPv6, xattr, uuid, and mount infrastructure.
- Depends heavily on `cifsfs.h`, `cifsglob.h`, `cifsproto.h`, `smb2proto.h`, `cifs_debug.h`, `cifs_fs_sb.h`, `fs_context.h`, `cached_dir.h`, optional DFS cache, and optional SWN netlink support.
- Uses dialect operation hooks from `struct smb_version_operations` for queryfs, fallocate, llseek, duplicate extents, copychunk, and negotiated read sizing.

## Integration Points

- Provides the VFS registration and operation tables that connect Linux filesystem syscalls to CIFS client implementations in sibling files.
- Owns global symbols declared in `cifsglob.h` by defining `DECLARE_GLOBALS_HERE` before including it.
- Calls initialization functions from ACL/idmap, SPNEGO, DFS, SWN, mapping, proc/debug, and cache subsystems.
- Uses `cifsproto.h` helpers for mount, unmount, root path construction, inode population, ACL hooks, path building, deferred close, fscache, and automount cleanup.

## Risks

- Init/exit unwind ordering is critical because many globals are shared across reconnect, workqueue, transport, and VFS paths.
- Superblock reuse must correctly compare mount contexts; using the wrong `cifs_sb` after `sget()` reuse would leak or misroute sessions.
- Copy/remap paths manipulate pagecache, fscache, netfs zero points, and remote file size; races here can cause stale cache or lost dirty data.
- Module parameter clamping affects memory usage and protocol limits; buffer-size changes must remain compatible with SMB message framing.
- Forced unmount and freeze paths interact with deferred close and pending requests, so lock ordering and wakeups matter.

## Test/Build Signals

- This source has many compile-time branches for `CONFIG_CIFS_STATS2`, `CONFIG_CIFS_DFS_UPCALL`, `CONFIG_CIFS_UPCALL`, `CONFIG_CIFS_SWN_UPCALL`, and `CONFIG_CIFS_NFSD_EXPORT`.
- Build coverage should include optional-feature matrix builds because this file owns init/exit labels and operation tables that change with those symbols.
- High-signal validation includes mounting/unmounting `cifs` and `smb3`, superblock reuse tests, statfs, chmod/chown/ACL, file copy range/remap, direct/strict/nobrl IO modes, forced unmount, freeze/thaw, and module load/unload with failure injection.
