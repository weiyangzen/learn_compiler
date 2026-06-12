# Research: sources/linux/fs/vboxsf/dir.c

## Purpose
`dir.c` implements directory and dentry operations for the VirtualBox shared-folder filesystem. It opens host directories, caches directory listings returned by the host, emits VFS directory entries, performs lookup/revalidation, and implements create, mkdir, atomic open, unlink/rmdir, rename, and symlink operations.

## Important APIs/data structures
The exported operation tables are `vboxsf_dir_fops`, `vboxsf_dentry_ops`, and `vboxsf_dir_iops`. Directory listing state is stored in `struct vboxsf_dir_info` and `struct vboxsf_dir_buf`, allocated by utility helpers. Host metadata arrives as variable-length `struct shfl_dirinfo`. Creation and opening use `struct shfl_createparms`, flags such as `SHFL_CF_DIRECTORY`, `SHFL_CF_ACT_CREATE_IF_NEW`, and access constants from `shfl_hostintf.h`.

## Control flow
`vboxsf_dir_open()` opens the host directory with `vboxsf_create_at_dentry()`, reads the full listing through `vboxsf_dir_read_all()`, and stores the listing in `file->private_data`. `vboxsf_dir_iterate()` repeatedly calls `vboxsf_dir_emit()` to translate cached `shfl_dirinfo` records into `dir_emit()` calls, converting names through NLS when needed. Lookup stats the host path and instantiates an inode on success. Create and atomic-open call the host create API, instantiate the dentry, and optionally preserve the host handle for the opened file. Remove, rename, and symlink convert dentries to host paths, call the wrapper API, and force parent restat after successful mutations.

## Dependencies
This file depends on `vfsmod.h` declarations, host protocol constants from `shfl_hostintf.h`, NLS conversion from `utils.c`, VFS dentry/inode APIs, and VirtualBox logging helpers. It relies on `WRAP_DIR_ITER()` for the `iterate_shared` wrapper.

## Integration points
`super.c` installs `vboxsf_dentry_ops` as the default dentry operations, and `utils.c` installs `vboxsf_dir_iops`/`vboxsf_dir_fops` on directory inodes. `file.c` consumes handles created during atomic open. Host operations are mediated through `vboxsf_wrappers.c`.

## Risks
Directory entries from the host are variable-sized and may be unaligned or corrupt; bounds checks around `b->used` are critical. Fake inode numbers are derived from directory position and can overflow on 32-bit systems, causing truncation. Directory cache freshness depends on open-time listing and dentry TTL revalidation, so host-side changes may not be visible immediately. Rename flag behavior is limited: unsupported VFS rename flags return `-EINVAL`, and directory rename flags differ from file rename flags.

## Test/build signals
Tests should cover readdir with many entries, NLS conversion failures, lookup of positive and negative dentries, create/open with `O_CREAT` and `O_EXCL`, mkdir, unlink/rmdir, symlink creation, rename replacement, and stale host-side changes. Build signals include successful linkage of `vboxsf_dir_fops`, `vboxsf_dir_iops`, and `vboxsf_dentry_ops` into the composite module.
