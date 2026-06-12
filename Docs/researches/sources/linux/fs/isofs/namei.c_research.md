# Research: sources/linux/fs/isofs/namei.c

## Purpose
This file implements directory lookup for isofs. It searches ISO directory records for a dentry name using the same Rock Ridge, Joliet, Acorn, and normal ISO name mapping rules as readdir.

## Important APIs and Data Structures
The exported function is `isofs_lookup`. Internal helpers include `isofs_cmp` and `isofs_find_entry`. Lookup tracks block and offset of the matched `struct iso_directory_record`, normalizes directory identities with `isofs_normalize_block_and_offset`, and returns an inode via `isofs_iget`.

## Control Flow
`isofs_lookup` allocates a scratch page for translated names and split directory entries, calls `isofs_find_entry`, frees the page, and returns `d_splice_alias` for the found inode or a negative dentry. `isofs_find_entry` reads directory blocks with `isofs_bread`, skips zero-length padding, handles directory records spanning buffer boundaries, validates name length, chooses the translated name source, filters hidden/associated entries, compares against the dentry using dentry operations when present, and returns normalized block/offset for the match.

## Dependencies
Dependencies include `isofs.h`, buffer-head reads, optional Joliet conversion, Rock Ridge filename parsing, Acorn/normal name translation, and VFS dentry comparison/splice helpers.

## Integration Points
`dir.c` exposes `isofs_dir_inode_operations.lookup = isofs_lookup`. The dentry comparison functions configured by `inode.c` determine case-sensitive or case-insensitive matching.

## Risks
Lookup and readdir must use identical name translation or userspace can see names that cannot be opened. Malformed directory records can produce invalid lengths or split entries. A zero return from `get_rock_ridge_filename` means fallback, while `-1` means ignore relocated entries.

## Test and Build Signals
Tests should compare `ls` output with `stat/open` success for plain ISO, Rock Ridge, Joliet, case-insensitive modes, hidden/associated filtering, split directory entries, and corrupt records.
