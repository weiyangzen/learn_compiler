# Research: sources/linux/fs/ocfs2/ioctl.h

## Purpose
Declares the public OCFS2 ioctl and file-attribute functions used by file operation tables and VFS attribute plumbing.

## Important APIs/data structures
- `ocfs2_fileattr_get()` reads OCFS2 inode attributes into a generic `struct file_kattr`.
- `ocfs2_fileattr_set()` applies generic file attribute changes under OCFS2 locking and journaling rules.
- `ocfs2_ioctl()` handles native ioctl commands for an open file.
- `ocfs2_compat_ioctl()` handles compat ioctl entry when `CONFIG_COMPAT` is enabled.

## Control flow
This header has no runtime control flow. It provides prototypes so file operation and inode operation definitions can dispatch to `ioctl.c` without exposing its internal info-request helpers.

## Dependencies
The declarations depend on kernel VFS types such as `struct dentry`, `struct mnt_idmap`, `struct file_kattr`, and `struct file`. Those are expected to be available through including translation units.

## Integration points
Included by OCFS2 file operation setup code and by `ioctl.c` itself. The prototypes connect generic VFS fileattr/ioctl entry points to OCFS2-specific locking, journaling, resize, trim, reflink, and extent-movement behavior.

## Risks
Prototype drift from VFS fileattr or ioctl signatures causes build failures or broken operation table assignment. Compat ioctl declaration must match the conditional implementation and caller expectations when building with or without compat support.

## Test/build signals
Compile OCFS2 with native and compat ioctl configurations. Build errors around `struct file_kattr`, `struct mnt_idmap`, or `ocfs2_compat_ioctl` indicate API mismatch. Runtime coverage comes from file flags, info ioctl, resize, trim, and move-extents tests.
