# Research: sources/linux/fs/afs/super.c

## Purpose
`super.c` implements AFS filesystem registration, mount option parsing, superblock creation/reuse, inode slab management, mount display, and `statfs()` volume status retrieval.

## Important APIs/Data Structures
- `afs_fs_type` registers the `"afs"` filesystem and fs_context operations.
- `afs_super_ops` defines statfs, inode allocation/free/destruction, eviction, drop, mount display, and writeback hooks.
- `afs_fs_init()`/`afs_fs_exit()` create/destroy the inode cache and register/unregister the filesystem.
- `afs_parse_source()`, `afs_parse_param()`, `afs_validate_fc()`, and `afs_get_tree()` implement mount setup.
- `struct afs_super_info` links a superblock to net namespace, cell, volume, flock mode, and dynamic-root status.

## Control Flow
Mount context initialization creates `afs_fs_context`, defaults to RO volume type and workstation cell, and installs parse/get_tree/free callbacks. Parsing accepts `source`, `autocell`, `dyn`, and `flock=` parameters. Validation rejects missing cells for non-dynroot mounts, obtains a key, detects aliases, creates a volume, and forces read-only/local locking for non-RW volumes. `afs_get_tree()` allocates super info, finds or creates a matching anonymous superblock, fills root inode/dentry for dynroot or volume root, and returns a dentry reference. Exit kills mountpoint timers, unregisters the filesystem, verifies no active inode objects remain, and destroys the slab cache.

## Dependencies
The file depends on VFS fs_context/superblock/inode APIs, net namespaces, fs parser helpers, netfs writeback, dynamic-root code, volume/cell/security logic, xattr handlers, fscache-aware inode state, and AFS/YFS volume-status RPCs.

## Integration Points
`main.c` calls filesystem init/exit. `mntpt.c` creates submount contexts that feed this parser. `security.c` supplies keys. `vl_alias.c` can redirect cells during validation. `volume.c`, `inode.c`, and `dynroot.c` supply volume activation and root inode creation. `validation.c` and operation code support `statfs()` through `afs_get_volume_status_operation`.

## Risks
Mount source parsing encodes AFS `%`/`#`, `.readonly`, `.backup`, and dynamic-root semantics; regressions alter user-visible mounts. Superblock reuse must match net namespace, cell, volume ID, and dynroot status. Inode cache initialization must reset all fields that can leak between reused slab objects. Teardown intentionally BUGs on active inode leaks.

## Test/Build Signals
Build signals include filesystem registration and fs_parser compatibility. Runtime tests should mount dynroot and explicit volumes, show expected `/proc/mounts` device/options, reuse existing superblocks, enforce read-only for RO/BK volumes, exercise `flock=` parsing, run `statfs()`, and unload/teardown without active inode warnings.
