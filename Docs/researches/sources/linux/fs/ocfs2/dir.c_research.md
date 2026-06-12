# Research: sources/linux/fs/ocfs2/dir.c

## Purpose
`dir.c` implements OCFS2 directory storage operations: validating directory blocks, hashing names, looking up entries, adding/updating/deleting entries, iterating for readdir, checking emptiness, creating new directories, expanding inline directories to extent-backed directories, maintaining indexed directory trees, and truncating directory indexes.

## Important APIs/Data Structures
- Public APIs include `ocfs2_find_entry()`, `ocfs2_update_entry()`, `ocfs2_delete_entry()`, `__ocfs2_add_entry()`, `ocfs2_readdir()`, `ocfs2_dir_foreach()`, `ocfs2_find_files_on_disk()`, `ocfs2_lookup_ino_from_name()`, `ocfs2_check_dir_for_entry()`, `ocfs2_empty_dir()`, `ocfs2_fill_new_dir()`, `ocfs2_prepare_dir_for_insert()`, `ocfs2_dx_dir_truncate()`, and `ocfs2_dir_trailer_from_size()`.
- `struct ocfs2_dir_lookup_result` ties together unindexed dirent location, indexed root/leaf location, hash information, and free-list predecessor.
- `struct ocfs2_dx_hinfo` stores major/minor TEA hash outputs for indexed directory lookup and insert.
- Directory block trailers (`struct ocfs2_dir_block_trailer`) store metadata ECC data, parent block, current block, free space length, and free-list links.
- Indexed directories use `struct ocfs2_dx_root_block`, `struct ocfs2_dx_leaf`, `struct ocfs2_dx_entry_list`, and `struct ocfs2_dx_entry` to map hashes to unindexed directory blocks.

## Control Flow
- Directory block read helpers validate metadata ECC and, when supported, validate trailers before returning buffers.
- Lookup chooses by directory form: inline data (`ocfs2_find_entry_id`), extent-backed linear scan (`ocfs2_find_entry_el`), or indexed search (`ocfs2_find_entry_dx`). Indexed lookup hashes the name, searches dx entries, then verifies the matching dirent in the referenced unindexed block.
- Insert preparation computes hash data if indexing is supported, finds free space in inline or extent directories, expands directories when needed, and for indexed directories reserves both an index slot and an unindexed dirent block.
- `__ocfs2_add_entry()` journals the target buffer, optionally inserts a dx entry, splits an existing dirent if needed, writes inode/type/name fields, recalculates free-list state, bumps directory i_version, and dirties the buffer.
- Delete chooses indexed, inline, or extent path. Indexed delete journals root/leaf state, removes the unindexed dirent, updates free-space trailer/free-list state, decrements root entry count, and removes the dx entry.
- Readdir locks the inode, downgrades from EX to PR after atime update when possible, then iterates inline or extent-backed blocks with i_version checks to recover from concurrent changes.
- New directory creation fills `.` and `..` entries, optionally adds trailers, and optionally attaches an indexed root containing initial entries.
- Inline directory expansion copies inline dirents to a new data block, updates inode dynamic features and extent list, may build a dx root/leaves, and returns lookup buffers for the pending insert.
- Indexed directory growth can expand an inline dx root to external leaves and rebalance full leaves by allocating a new cluster and moving entries based on split hash.

## Dependencies
- OCFS2 filesystem internals: inode/superblock structures, dynamic feature bits, metadata ECC, journal access/dirty helpers, extent maps/trees, allocator contexts, quotas, system files, buffer-head I/O, block checks, and tracepoints.
- Kernel VFS helpers: `dir_emit`, inode i_version, timestamps, file private data, buffer heads, sorting, quota operations, and highmem/slab utilities.
- Directory formats and constants come from OCFS2 on-disk structures such as `ocfs2_dir_entry`, `ocfs2_dinode`, dx root/leaf blocks, and trailer signatures.

## Integration Points
- Namei create/link/unlink/rename paths use lookup, prepare, add, update, and delete helpers while holding appropriate directory locks.
- VFS readdir calls `ocfs2_readdir()` through file operations elsewhere.
- Allocation and journaling subsystems provide transactions, metadata/data allocation, quota charging, and extent insertion during directory growth.
- Dcache/name lookup code consumes lookup results and block numbers to instantiate dentries and attach dentry locks.

## Risks
- The file supports multiple directory layouts. Bugs in dispatch between inline, unindexed extent, and indexed forms can corrupt directory data or leak buffers.
- Journal ordering is critical, especially when indexed insert/delete updates both dx structures and unindexed dirent blocks.
- Directory trailers look like normal data unless initialized and skipped correctly; missing trailer checks can make insertion overwrite trailer metadata.
- Rebalancing indexed leaves intentionally changes old and new leaf clusters in a careful order; failures in the middle must not expose unindexed or invalid dx data.
- Inline-to-extent conversion changes inode feature bits and extent layout while preserving names. Any mismatch can make previously valid directories unreadable.
- Lookup result ownership is buffer-head based, so callers must use `ocfs2_free_dir_lookup_result()` to avoid leaks.

## Test/Build Signals
- Build coverage should include configurations with inline data, metadata ECC, indexed directories, quota, and tracing enabled.
- Functional tests should cover lookup/add/delete/update in inline, unindexed extent, inline dx-root, and external dx-leaf directories.
- Stress tests should include growing directories past inline capacity, expanding inline dx roots, rebalancing full dx leaves, readdir while directory i_version changes, corrupt dirent/trailer detection, and directory emptiness checks for indexed and unindexed directories.
