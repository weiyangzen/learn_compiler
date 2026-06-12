# Research: sources/linux/fs/overlayfs/dir.c

## Purpose

This file implements overlayfs directory inode operations and upper-layer mutation helpers. It handles creation, temporary objects, whiteouts, opaque directories, hardlinks, unlink/rmdir, rename, redirect xattrs, tmpfile creation, credential overrides for creation, and final VFS operation table registration for directories.

## Important APIs/Data Structures

- `ovl_create_real()` creates real upper objects for regular files, directories, special files, symlinks, or hardlinks.
- `ovl_create_temp()` creates temporary workdir objects.
- `ovl_cleanup()`, `ovl_cleanup_and_whiteout()`, and `ovl_whiteout()` clean temporary objects and install whiteouts.
- `ovl_create_object()` backs VFS create, mkdir, mknod, and symlink.
- `ovl_link()`, `ovl_unlink()`, `ovl_rmdir()`, and `ovl_rename()` implement directory mutation operations.
- `ovl_set_redirect()` computes and stores redirect xattrs for moved lower/merge objects.
- `struct ovl_renamedata` extends `struct renamedata` with overlay-specific rename state.
- `ovl_dir_inode_operations` exposes the directory operation table.

## Control Flow

Creation begins by copying up the parent, acquiring write access, preallocating an overlay inode, initializing ownership, and creating or replacing a real upper entry. If the dentry currently represents a whiteout, creation happens in the workdir and is renamed over the whiteout; directories may use `RENAME_EXCHANGE` and cleanup. Normal creation creates directly in the upper parent and then instantiates the overlay dentry.

Remove operations check whether directories are empty when lower content or whiteouts matter, copy up the parent, start nlink tracking, and either remove a pure upper object or replace a lower-positive object with a whiteout. Rename has a staged flow: validate supported flags and move capability, copy up source and parents, handle target nlink tracking, set whiteout/exchange flags, possibly clear empty directories, set impure/redirect/opaque metadata, perform the real rename, clean old whiteouts, update nlinks, and copy ctime.

## Dependencies

The file depends on Linux VFS directory operations, xattrs, security hooks, credentials, POSIX ACLs, atomics, namei, and backing-file tmpfile helpers. It relies on overlayfs helpers for copy-up, dentry state, upper lookups, write guards, real VFS wrappers, ACL setting, cache cleanup, nlink tracking, redirect state, and directory modification notifications.

## Integration Points

`copy_up.c` uses `ovl_create_temp()`, `ovl_cleanup()`, and real upper creation helpers. `file.c` uses `ovl_file_alloc()` in tmpfile creation. `inode.c` installs `ovl_dir_inode_operations` for directory inodes. `export.c` relies on indexed/redirect behavior produced by directory operations for file-handle decode consistency. Kconfig redirect and index defaults influence rename and hardlink behavior.

## Risks

Directory mutation combines multiple fragile invariants: whiteouts must correctly hide lower entries, opaque directories must prevent accidental lower merge, redirect xattrs must be set before moves that would otherwise require recursive copy-up, and nlink accounting must remain consistent for indexed hardlinks. Error paths must clean workdir temporaries without removing live upper entries. Credential override must preserve correct creator ownership while still satisfying LSM hooks.

## Test/Build Signals

Runtime signals include create/mkdir/mknod/symlink over normal negative dentries and whiteouts, hardlink of lower-origin files, unlink and rmdir of lower and upper objects, empty merged directory removal, rename with overwrite and exchange, redirect-dir behavior across directories, tmpfile creation when upper supports it, ACL inheritance, and correct dentry invalidation after upper changes. Build signals include all VFS inode operation callbacks matching current kernel prototypes.
