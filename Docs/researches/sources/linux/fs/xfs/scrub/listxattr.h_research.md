# Research: sources/linux/fs/xfs/scrub/listxattr.h

## Purpose
`listxattr.h` declares callback types and the common xattr walking API for scrub code.

## Important APIs/Data Structures
`xchk_xattr_fn` receives scrub context, inode, attr flags, name, name length, optional value pointer, value length, and caller private data. `xchk_xattrleaf_fn` is an optional callback between leaf blocks. `xchk_xattr_walk` drives the traversal.

## Control Flow
Callers provide an attribute callback and optional leaf callback. The implementation invokes the attribute callback for every xattr entry and the leaf callback while advancing node-format leaf chains.

## Dependencies
The header relies on `struct xfs_scrub` and `struct xfs_inode` declarations from including translation units.

## Integration Points
Parent pointer, xattr, and inode-related scrub/repair code can share this walker to inspect attribute namespaces uniformly across shortform, leaf, and node formats.

## Risks
Remote attribute values are represented with a NULL value pointer and length; callbacks must not assume value bytes are present. Callback errors abort the walk.

## Test/Build Signals
Compile coverage should include callbacks from multiple scrubbers. Runtime tests should ensure callbacks receive correct flags/name/value metadata for local and remote attrs.
