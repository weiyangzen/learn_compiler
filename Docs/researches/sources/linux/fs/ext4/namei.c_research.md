# Research: sources/linux/fs/ext4/namei.c

## Purpose

`namei.c` implements ext4 directory name lookup and directory mutation operations. It is the main bridge between VFS inode operations and ext4 directory storage, covering lookup, parent lookup, create, link, unlink, mkdir, rmdir, mknod, tmpfile, symlink, rename, and RENAME_EXCHANGE.

The file also owns htree directory indexing support, directory entry checksum handling, casefolded and encrypted name comparison, inline-directory fallback paths, and fast commit tracking for directory changes.

## Important APIs and Data Structures

- `ext4_dir_inode_operations` exports ext4 directory operations to the VFS.
- `ext4_special_inode_operations` provides common operations for special inodes.
- `struct dx_root`, `struct dx_node`, `struct dx_entry`, `struct dx_frame`, and `struct dx_map_entry` model htree indexed directories.
- `struct dx_tail` stores htree checksum metadata, while `struct ext4_dir_entry_tail` stores leaf directory block checksums.
- `struct ext4_renament` bundles all state needed for rename source and destination entries, including directory entry buffers and optional `..` entry buffers.
- `ext4_lookup()`, `ext4_find_entry()`, and `ext4_dx_find_entry()` implement name lookup.
- `__ext4_add_entry()`, `ext4_dx_add_entry()`, `add_dirent_to_buf()`, and `ext4_insert_dentry()` implement directory insertion.
- `ext4_delete_entry()` and `ext4_generic_delete_entry()` implement directory entry deletion.
- `ext4_rename2()`, `ext4_rename()`, and `ext4_cross_rename()` implement the rename variants.

## Control Flow

Lookup starts in `ext4_lookup()`, which prepares an encrypted or casefold-aware `ext4_filename`, searches with `__ext4_find_entry()`, validates the inode number, loads the target inode with `ext4_iget()`, and returns it through `d_splice_alias()`. `__ext4_find_entry()` first tries inline data, then htree lookup if the directory is indexed, and finally a linear directory-block scan with bounded readahead.

Htree lookup uses `dx_probe()` to validate and descend index blocks, then `ext4_dx_find_entry()` searches the chosen leaf and continuation leaves. Htree readdir uses `ext4_htree_fill_tree()` to walk leaves in hash order and store entries in the directory file's htree cache.

Directory insertion starts with `__ext4_add_entry()`. It prepares the filename, tries inline insertion, then uses htree insertion for indexed directories. If a one-block directory fills and dir_index is enabled, `make_indexed_dir()` converts it to an indexed directory. Full htree leaf blocks are split by `do_split()`, which hashes and sorts entries, moves a suffix into a new block, updates the index, and then inserts the new entry.

Create, mknod, mkdir, symlink, link, and tmpfile functions create or update inodes inside journal transactions, add directory entries, mark inode and directory metadata dirty, and track fast commit events where supported. Failure paths commonly drop links, add newly created inodes to the orphan mechanism, unlock new inodes, and stop the journal handle.

Unlink and rmdir locate the directory entry, journal its deletion, update ctime/mtime and link counts, add zero-link inodes to the orphan list, and invalidate casefolded negative dentries. Rename validates source and target entries before starting the transaction, optionally creates a whiteout inode, replaces or adds the destination entry, deletes or replaces the source entry, fixes directory `..` entries for cross-directory directory renames, adjusts link counts, and records or disables fast commit tracking according to the operation.

## Dependencies

The file depends heavily on ext4 core helpers from `ext4.h`, journal helpers from `ext4_jbd2.h`, xattr and ACL declarations, and tracepoints from `trace/events/ext4.h`. It calls into inline data helpers, fscrypt name preparation and matching, Unicode casefold helpers, fsverity-independent VFS dentry functions, quota initialization, inode allocation, and JBD2 metadata journaling.

Important external ext4 dependencies include `ext4_bread()`, `ext4_bread_batch()`, `ext4_append()`, `ext4_new_inode_start_handle()`, `ext4_orphan_add()`, `ext4_orphan_del()`, `ext4_mark_inode_dirty()`, `ext4_handle_dirty_metadata()`, `ext4_fc_track_create()`, `ext4_fc_track_unlink()`, and `ext4_fc_mark_ineligible()`.

## Integration Points

`ext4_dir_inode_operations` is the main VFS integration point. Each operation performs VFS-level work under ext4's journaling, quota, encryption, and directory-format constraints.

Directory block I/O integrates with checksumming through `ext4_read_dirblock()`, `ext4_dirblock_csum_verify()`, `ext4_handle_dirty_dirblock()`, and htree checksum helpers. Indexed directories integrate with the htree format and fall back to linear scanning only when that is allowed.

Name handling integrates with fscrypt and Unicode casefolding. For encrypted and casefolded directories, the code may hash normalized names into directory entries and must avoid caching negative dentries in cases where the VFS cannot safely represent case-insensitive negatives.

Fast commit integration appears throughout create, link, unlink, and rename. Directory renames and cross renames can be marked ineligible because replay cannot handle all affected `..` updates.

## Risks

Directory corruption detection is central. Many paths validate `rec_len`, inode numbers, htree limits, htree depth, checksums, and `.` or `..` entries. Weakening those checks risks accepting malformed blocks or looping over corrupt records.

Rename is the most delicate mutation path. It spans two directories, optional target replacement, optional whiteout creation, directory parent updates, link-count changes, and fast commit policy. Error handling after partial directory-entry changes must preserve recoverability.

Casefolded and encrypted directories are easy to regress because lookup can depend on normalized names, encryption keys, hash-in-dirent support, and fallback behavior when keys appear after lookup preparation.

Htree splitting must keep directory leaf checksums, index node checksums, entry packing, hash continuation bits, and journal ordering consistent. Failures during conversion to indexed directories still need to dirty earlier metadata to avoid persistent corruption.

## Test and Build Signals

Build signals include compiling ext4 with combinations of `CONFIG_UNICODE`, `CONFIG_FS_ENCRYPTION`, metadata checksums, inline data, and fast commit. Runtime signals should cover lookup, create, unlink, symlink, hard link, mkdir, rmdir, tmpfile link, rename, RENAME_EXCHANGE, and RENAME_WHITEOUT.

Important tests include htree directory growth past one block, htree index split at multiple levels, metadata checksum failure handling, casefolded lookup with and without encryption keys, inline directory conversion, crash recovery of create/unlink/rename, link-count behavior near `EXT4_LINK_MAX`, and fsck-clean results after stress renames.
