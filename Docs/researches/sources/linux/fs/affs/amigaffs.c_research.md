# Research: sources/linux/fs/affs/amigaffs.c

## Purpose
Implements AFFS on-disk structure helpers: directory hash-chain insertion/removal, link-chain removal, object deletion, checksums, timestamp conversion, protection/mode conversion, diagnostics, and filename validation/copying.

## Important APIs/data structures
- `affs_insert_hash()` and `affs_remove_hash()` update directory hash tables/chains.
- `affs_remove_header()` removes files/directories/links and coordinates hash and link chains.
- `affs_checksum_block()` and `affs_fix_checksum()` compute and update Amiga block checksums.
- `affs_secs_to_datestamp()`, `affs_prot_to_mode()`, and `affs_mode_to_prot()` translate time and protection metadata.
- `affs_check_name()` and `affs_copy_name()` enforce/copy AFFS BSTR-style names.
- `affs_get_metadata_bhs()` exposes per-inode metadata buffer tracking.

## Control flow
Insertion hashes the name, walks the target bucket chain, writes parent/hash-chain fields into the new header, fixes checksums, links it from the directory or previous chain node, and dirties metadata. Removal walks the same chain and splices out the target. `affs_remove_header()` locks link and directory state, checks directory emptiness for directories, removes the header from its parent, then either removes one hardlink block or clears the inode link count. Checksum helpers sum big-endian words and store the negative sum at the checksum field.

## Dependencies
Depends on `affs.h` macros, `AFFS_TAIL/HEAD`, bitmap freeing, inode lookup, metadata buffer marking, VFS inode version/time helpers, and mount flags.

## Integration points
Called by `namei.c` for create/link/unlink/rename paths, by `inode.c` for mode/time conversion and metadata sync, by `bitmap.c` and `super.c` for checksum validation/updates, and by symlink/name code for filename handling.

## Risks
Directory hash manipulation is non-journaled; partial failure during rename or link handling can leave chains inconsistent. Hardlink removal has special handling when the primary header block cannot be freed because it is the inode number. Checksum delta updates must match every pointer mutation. Filename truncation rules differ depending on mount options.

## Test/build signals
Runtime tests should create, link, unlink, rmdir, and rename entries while running fsck-like validation of hash chains and checksums. Build coverage is through `affs.o`.
