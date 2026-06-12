# Research: sources/linux/fs/affs/symlink.c

## Purpose
Implements AFFS symlink pagecache read and symlink inode operations.

## Important APIs/data structures
- `affs_symlink_read_folio()` reads and translates a symlink target into a folio.
- `affs_symlink_aops` exposes `.read_folio`.
- `affs_symlink_inode_operations` uses `page_get_link` and `affs_setattr`.
- `struct slink_front` stores the on-disk symlink name.

## Control flow
Read-folio reads the symlink header block, points at `slink_front->symname`, prepends the configured prefix for targets containing an Amiga assign/volume separator, translates doubled slashes into parent-directory components, copies up to 1023 bytes into the folio, terminates with NUL, marks the folio uptodate, and unlocks it. Failure to read the block unlocks and returns `-EIO`.

## Dependencies
Depends on `affs_bread/brelse`, superblock symlink prefix/volume state, `symlink_lock`, `page_get_link`, and `affs_setattr()`.

## Integration points
`affs_iget()` assigns these operations for `ST_SOFTLINK`; `affs_symlink()` creates symlink headers in `namei.c` and stores text in the same area this file reads.

## Risks
Path translation is AFFS-specific and bounded by a 1023-byte output buffer; prefix changes during read are protected only while copying the prefix. Malformed symlink blocks without NUL termination rely on the bounded loop but still expose legacy path semantics.

## Test/build signals
Tests should read relative symlinks, absolute/volume-prefixed symlinks, paths with parent-directory encodings, long targets near the 1023-byte limit, and symlink setattr behavior.
