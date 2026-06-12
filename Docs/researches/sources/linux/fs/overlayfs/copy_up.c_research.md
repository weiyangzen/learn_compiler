# Research: sources/linux/fs/overlayfs/copy_up.c

## Purpose

This file implements overlayfs copy-up. Copy-up materializes lower-layer objects into the upper layer when a write, metadata change, rename, export encode, or other operation requires an upper object. It handles data copying, metadata copying, xattrs, ACLs, file attributes, metacopy, fsverity digest metadata, index entries, origin file handles, temporary-file strategies, and parent/alias state updates.

## Important APIs/Data Structures

- Public entry points are `ovl_maybe_copy_up()`, `ovl_copy_up_with_data()`, and `ovl_copy_up()`.
- `struct ovl_copy_up_ctx` carries source dentry, parent, lower path, stat data, symlink target, destination directory/name, workdir, origin file handle, and copy-up mode flags.
- `ovl_copy_xattr()` copies non-private xattrs, security xattrs, and POSIX ACLs from lower to upper.
- `ovl_encode_real_fh()`, `ovl_get_origin_fh()`, and `ovl_set_origin_fh()` create and store origin file handles.
- `ovl_copy_up_file()` copies file data using clone-file-range when possible, then splice-based chunks with hole skipping.
- `ovl_copy_up_metadata()` copies xattrs, fileattr, origin, metacopy metadata, size, mode, owner, and timestamps.
- `ovl_copy_up_workdir()` and `ovl_copy_up_tmpfile()` are the two main creation strategies.

## Control Flow

`ovl_maybe_copy_up()` first checks whether open flags require copy-up. `ovl_copy_up_flags()` verifies lowerdata, walks upward to copy up the highest missing ancestor first, and calls `ovl_copy_up_one()` under overlay credentials. `ovl_copy_up_one()` collects lower attributes, checks id mappings, decides metadata-only versus full data copy, records parent timestamp data, obtains symlink targets when needed, serializes with `ovl_copy_up_start()`, and performs either normal copy-up, link-up of an already indexed object, or data copy for a previous metacopy inode.

`ovl_do_copy_up()` decides whether the object needs an index, whether it should be copied into the index directory, and whether an origin file handle should be stored. Regular files can use `O_TMPFILE`; directories, special files, symlinks, and files without tmpfile support use a workdir temporary dentry followed by rename. After success, it updates upper aliases, inode flags such as `OVL_INDEX`, `OVL_UPPERDATA`, digest flags, and parent timestamps.

## Dependencies

The file depends on Linux VFS file operations, xattrs, ACLs, fileattr, splice, security hooks, credentials, exportfs handles, namei, and fsverity helpers. It calls many overlayfs helpers declared outside this file, including path lookup/accessors, xattr wrappers, write guards, temp creation, index lookup/name generation, inode updates, metacopy helpers, lowerdata verification, and copy-up serialization.

## Integration Points

`dir.c` calls copy-up before create, link, unlink, rmdir, and rename operations that require an upper parent or source. `file.c` calls `ovl_maybe_copy_up()` during open and may later force upper data access after metacopy. `inode.c` uses full-data copy-up for truncate and metadata copy-up for setattr. `export.c` can copy up ancestors to make file handles decodable. `Kconfig` options for index, NFS export, redirects, and metacopy directly affect behavior in this file.

## Risks

Copy-up is high-risk because it must preserve data, metadata, security labels, capabilities, ACLs, immutable/append-only semantics, and stable inode identity. Data copy must handle holes, partial copies, signals, clone fallbacks, and fsync policy. Metadata copy intentionally copies data before xattrs so writes do not clear capabilities after they were restored. Index and origin handling must avoid breaking lower hardlinks or NFS export decode. Temporary object cleanup must be reliable on every error path.

## Test/Build Signals

Runtime signals include opening lower files for write, truncating lower files, chown/chmod without data copy under metacopy, writing metacopy files and removing the metacopy xattr, preserving ACLs/security xattrs/capabilities, preserving immutable/append-only protection through overlay metadata, sparse file copy-up, symlink copy-up, directory copy-up into index, and cleanup of failed workdir/tmpfile operations. Build signals include availability of exportfs, xattr, ACL, fileattr, splice, and fsverity-dependent helpers.
