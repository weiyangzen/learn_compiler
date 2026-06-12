# Research: sources/linux/fs/minix/dir.c

## Purpose
`dir.c` implements MINIX directory file operations and directory-entry manipulation helpers. It reads directory entries for userspace, finds entries by name, adds and removes links, initializes `"."`/`".."`, checks directory emptiness, updates entries for rename/link operations, and resolves inode numbers by name.

## Important APIs and Data Structures
The file publishes `minix_dir_operations` with `llseek`, `read`, `iterate_shared`, and `fsync`. Exported/internal helpers used by MINIX namei code include `minix_find_entry()`, `minix_add_link()`, `minix_delete_entry()`, `minix_make_empty()`, `minix_empty_dir()`, `minix_set_link()`, `minix_dotdot()`, and `minix_inode_by_name()`.

Directory entries are either `struct minix_dir_entry` or `struct minix3_dir_entry`, selected by `minix_sb(sb)->s_version`. Directory entry size and name length come from `struct minix_sb_info` fields `s_dirsize` and `s_namelen`.

## Control Flow
`minix_readdir()` aligns `ctx->pos` to entry size, iterates directory folios, maps each folio locally, selects V1/V2 or V3 entry format, and emits nonzero inode entries with `dir_emit()`. `minix_find_entry()` scans the same directory layout and returns a mapped folio plus entry pointer for the caller to release.

`minix_add_link()` scans existing pages and one expansion page for a free slot or i_size boundary, rejects duplicates, prepares the target chunk, writes the name and inode number, commits the chunk, updates directory timestamps, marks the inode dirty, and optionally synchronizes. Delete and set-link follow the same prepare/commit/timestamp pattern. `minix_make_empty()` creates initial dot entries in a new directory. `minix_empty_dir()` accepts only valid `"."` and `".."` entries.

## Dependencies
This file depends on `minix.h`, buffer-head write helpers, folio/pagecache APIs, local kmap helpers, and VFS directory iteration. It calls `minix_prepare_chunk()` and `minix_fsync()` from other MINIX units and uses generic file helpers.

## Integration Points
MINIX name lookup, create, unlink, mkdir, rmdir, and rename paths depend on these helpers. Regular directory file descriptors use `minix_dir_operations`. Directory modifications integrate with writeback through `block_write_end()`, `filemap_write_and_wait()`, and `sync_inode_metadata()` for dirsync semantics.

## Risks
The code handles two wire directory formats by casting the same memory; mistakes in `s_dirsize` or version detection corrupt entries. Many functions return mapped folio pointers and rely on callers or local cleanup to call `folio_release_kmap()`. `minix_add_link()` searches one page beyond current pages for expansion and locks the folio while operating beyond i_size. Name comparison preserves historical fixed-length name semantics.

## Test and Build Signals
Runtime tests should list directories, lookup long and exact-length names, create/delete many entries across folio boundaries, mkdir/rmdir with dot entries, rename directories via dotdot/set_link, test dirsync behavior, and mount V1/V2/V3 images. Build signals include successful use of folio and buffer-head directory helpers.
