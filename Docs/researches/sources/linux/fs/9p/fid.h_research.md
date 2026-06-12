# Research: sources/linux/fs/9p/fid.h

## Purpose
Declares 9P fid management helpers and inline fid utilities.

## Important APIs/data structures
Prototypes cover inode fid search, dentry fid lookup/add, open fid add, parent lookup, fid clone, and `v9fs_fid_add_modes`. The inline mode helper sets `P9L_DIRECT` or `P9L_NOWRITECACHE` according to session cache flags, qid version, direct I/O, sync, and open flags.

## Control flow
Most flow is compile-time inline helper logic. `clone_fid` performs a zero-element walk when the input fid is valid, and `v9fs_parent_fid` delegates to parent dentry lookup.

## Dependencies
Depends on p9 fid/client definitions, VFS inode/dentry types, 9P cache flag constants, and Linux open flag constants.

## Integration points
Used by nearly every 9P VFS file to obtain, clone, and annotate fids before remote protocol operations.

## Risks
Mode annotation controls cache coherency; wrong flags can enable caching for synthetic/versionless files or disable writeback unnecessarily. Inline clone preserves error pointers, so callers must still handle `IS_ERR`.

## Test/build signals
Build signals are common 9P compile coverage and cache-mode behavior in open/create tests.
