# Research: sources/linux/fs/vboxsf/file.c

## Purpose
`file.c` implements regular-file and symlink behavior for vboxsf. It maps VFS open, read, write, mmap, writeback, and symlink-read operations onto VirtualBox shared-folder host handles, while maintaining a per-inode list of open host handles for writeback.

## Important APIs/data structures
The central private object is `struct vboxsf_handle`, containing a host handle, shared-folder root, access flags, `kref`, and list node. Exported operation tables are `vboxsf_reg_fops`, `vboxsf_reg_iops`, `vboxsf_reg_aops`, and `vboxsf_lnk_iops`. Public helpers `vboxsf_create_sf_handle()` and `vboxsf_release_sf_handle()` are used by directory atomic-open and local release paths.

## Control flow
`vboxsf_file_open()` translates Linux open flags into shared-folder create/access flags, calls `vboxsf_create_at_dentry()`, and stores a new `vboxsf_handle` in `file->private_data`. Release writes back dirty pages, removes the handle from the inode list, and closes it through `kref`. Page reads call `vboxsf_read()` into a mapped folio and zero the tail. Writes use `vboxsf_write()` from `write_end()` and from writeback, with writeback borrowing any open writable handle from the inode's handle list. `mmap_prepare` installs vm ops that force writeback on VMA close. Symlink resolution builds the host path and calls `vboxsf_readlink()`.

## Dependencies
The file depends on VFS pagecache helpers, folio APIs, mmap helpers, VirtualBox host wrapper functions, and per-inode state from `struct vboxsf_inode`. It assumes `utils.c` revalidation handles cache invalidation when host-side mtimes change.

## Integration points
`utils.c` assigns these operations to regular-file and symlink inodes. `dir.c` uses `vboxsf_create_sf_handle()` when atomic create-open returns a host handle. `vboxsf_wrappers.c` supplies read, write, close, create, and readlink calls. The generic read/write iterators use this file's address-space operations for pagecache I/O.

## Risks
Host-side changes are not continuously coherent; the comments document that only open-time revalidation is guaranteed for guest reads. Writeback can fail with `-EBADF` if no writable handle remains, so close ordering matters. Dirty data is forced out on file and VMA close because the host API has no later handle-independent write path. Partial writes and short host writes must maintain pagecache and inode size consistency. Access flag comparisons in `vboxsf_get_write_handle()` require exact access constants.

## Test/build signals
Exercise open modes, truncation, append, read/write pagecache paths, mmap writeback on VMA close, writeback after multiple handles, symlink readlink, and cache invalidation after host-side mtime changes. Build signals include address-space operation compatibility with current folio/writeback APIs and successful use of `.mmap_prepare`.
