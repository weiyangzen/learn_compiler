# Research: sources/linux/fs/hpfs/ea.c

## Purpose
This file reads, writes, creates, updates, and removes HPFS extended attributes used for Unix metadata and symlink targets.

## Important APIs and Data Structures
`hpfs_ea_ext_remove()` frees external EA lists. `hpfs_read_ea()` copies a named EA into a caller buffer. `hpfs_get_ea()` allocates and returns a named EA value. `hpfs_set_ea()` updates or creates a same-size EA. It uses `struct extended_attribute`, inline fnode EA areas, external EA sectors, and optional anode-backed EA storage.

## Control Flow
Read operations first scan inline fnode EAs, then scan external EA records by reading record headers and names from the external stream. Indirect EAs are followed through `ea_sec()`, `ea_len()`, and `ea_in_anode()`. Set operations update an existing same-size attribute in place, append inline if the fnode has space, migrate small inline EAs to external sectors when needed, grow external storage, and write the new record header/name/value.

## Dependencies
The file depends on EA stream helpers in `anode.c`, sector allocation from `alloc.c`, fnode EA layout helpers from `hpfs_fn.h`, and HPFS error reporting.

## Integration Points
`inode.c` uses EAs for UID, GID, MODE, and DEV metadata. `namei.c` stores symlink targets in the `SYMLINK` EA and `hpfs_symlink_read_folio()` reads them back. `anode.c` removes external EAs when deleting fnodes.

## Risks
The setter cannot change the size of an existing EA; mismatched sizes are ignored. Some external/anode creation code paths are rarely used and include explicit comments about limited confidence. EA record-boundary corruption can stop scans or leak storage. Size checks prevent copying values larger than caller buffers.

## Test and Build Signals
Runtime signals include reading and writing UID/GID/MODE/DEV EAs, creating symlinks through the SYMLINK EA, migrating inline EAs to external sectors, deleting files with indirect EAs, and error handling for malformed EA lists.
