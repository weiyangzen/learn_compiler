# Research: sources/linux/fs/vboxsf/utils.c

## Purpose
`utils.c` provides common vboxsf helpers for inode allocation/initialization, host stat and create wrappers by dentry, attribute updates, path conversion, charset conversion, dentry revalidation, and directory-list buffer management. It is the translation layer between Linux VFS objects and VirtualBox shared-folder metadata.

## Important APIs/data structures
Important APIs include `vboxsf_new_inode()`, `vboxsf_init_inode()`, `vboxsf_create_at_dentry()`, `vboxsf_stat()`, `vboxsf_stat_dentry()`, `vboxsf_inode_revalidate()`, `vboxsf_getattr()`, `vboxsf_setattr()`, `vboxsf_path_from_dentry()`, `vboxsf_nlscpy()`, `vboxsf_dir_info_alloc/free()`, and `vboxsf_dir_read_all()`. It operates on `struct vboxsf_sbi`, `struct vboxsf_inode`, `struct shfl_fsobjinfo`, `struct shfl_string`, and directory buffer structs.

## Control flow
New inodes are allocated with cyclic IDR inode numbers and generation tracking. `vboxsf_init_inode()` maps host mode bits and metadata into Linux inode mode, ownership, size, blocks, timestamps, and operation tables. Revalidation checks the TTL and `force_restat`, stats the host object, refreshes inode attributes, and invalidates pagecache when mtime increased. `vboxsf_setattr()` opens the host object for attribute writes, sends file info or size changes through `vboxsf_fsinfo()`, and restats afterward. Path conversion builds a raw dentry path and optionally converts from the mount NLS charset to UTF-8. Directory reading loops over `vboxsf_dirinfo()` into 16 KiB buffers until end-of-directory.

## Dependencies
The file depends on VFS inode/dentry/path helpers, IDR, NLS conversion, UTF helpers, pagecache invalidation, and VirtualBox wrapper functions. It uses host protocol definitions from `shfl_hostintf.h` and operation tables declared in `vfsmod.h`.

## Integration points
`dir.c` uses path, stat, create, inode instantiation, NLS copy, and directory-buffer helpers. `file.c` relies on `force_restat` and address-space operation assignment. `super.c` uses inode initialization and root stat data during mount. Host calls are routed through `vboxsf_wrappers.c`.

## Risks
Cache coherency is best-effort and based on mtime/TTL; host-side changes can race with guest operations. Mode conversion only preserves selected Unix permission/type bits and applies mount masks or overrides. Path construction must fit within `PATH_MAX` including `shfl_string` header and must handle charset conversion failures. `vboxsf_setattr()` handles size separately from other attributes, so partial failures can leave host and inode state needing restat. Directory buffer handling must tolerate host `-EILSEQ` and end-of-directory positive returns.

## Test/build signals
Tests should cover inode mode mapping for regular files, directories, and symlinks; mount uid/gid/mask options; forced and TTL-based revalidation; cache invalidation on mtime change; truncate and chmod/utime through setattr; long path failures; non-UTF8 NLS conversion; and directory listing across multiple buffers.
