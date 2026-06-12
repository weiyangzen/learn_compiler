# Research: sources/linux/fs/hpfs/dir.c

## Purpose
This file implements HPFS directory VFS operations: directory release, seek, readdir, and lookup.

## Important APIs and Data Structures
`hpfs_dir_ops` exposes directory file operations. `hpfs_lookup()` resolves names to inodes. `hpfs_readdir()` emits dot entries and HPFS dirents through `dir_emit()`. Directory positions use encoded dnode sector and dirent index values tracked through dnode helpers.

## Control Flow
`hpfs_readdir()` locks the filesystem, validates directory structures when checks are enabled, handles synthetic `.` and `..`, registers the file position, maps successive dirents with `map_pos_dirent()`, skips first/last sentinel entries, translates case if requested, and emits names. `hpfs_lookup()` validates the requested name, searches the dnode tree with `map_dirent()`, obtains or initializes the inode, fills metadata from the dirent, and rejects unsupported ACL/XPERM entries on writable mounts.

## Dependencies
The file depends on dnode traversal helpers, name validation and translation, fnode mapping for strict checks, inode initialization and file/directory operation tables, and the global HPFS lock.

## Integration Points
`namei.c` uses the lookup operation table exported here. `dnode.c` maintains live readdir positions during directory mutation so `readdir()` can continue after splits or deletions.

## Risks
Directory positions are nontrivial and can become invalid on corrupted trees, producing `-EIOERROR` or sentinel position 12. Unsupported HPFS386 ACL or extended-permission bits make lookup fail on writable mounts. Strict check mode performs extra validation that can expose latent disk corruption.

## Test and Build Signals
Runtime signals include `ls`, `find`, `seekdir/telldir`, case-translation mount behavior, lookup of files with and without EAs, and mutation during directory iteration without stale-position crashes.
