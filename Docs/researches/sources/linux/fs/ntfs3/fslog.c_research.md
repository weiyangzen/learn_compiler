# Research: sources/linux/fs/ntfs3/fslog.c

## Purpose

`fslog.c` implements NTFS `$LogFile` analysis and replay for mount-time recovery. It reads restart pages, validates log/restart structures, reconstructs open-attribute, dirty-page, transaction, and attribute-name tables, finds the last valid LSN, performs redo for dirty pages, performs undo for uncommitted transactions, updates MFT mirror state, and then writes clean restart areas back to `$LogFile`.

The code is intentionally defensive: most helpers validate offsets, lengths, signatures, update-sequence arrays, restart-table links, index records, MFT records, and LSN ordering before applying logged changes. Unsupported log versions or inconsistent records mark the volume dirty/error or leave `NTFS_FLAGS_NEED_REPLAY` set.

## Important APIs/Data Structures

- On-disk restart/log structs include `RESTART_HDR`, `RESTART_AREA`, `CLIENT_REC`, `LFS_RECORD_HDR`, `LOG_REC_HDR`, `RECORD_PAGE_HDR`, `NTFS_RESTART`, `RESTART_TABLE`, `OPEN_ATTR_ENRTY`, `DIR_PAGE_ENTRY`, and `TRANSACTION_ENTRY`.
- `enum NTFS_LOG_OPERATION` enumerates redo/undo operations such as file record initialization, attribute create/delete/update, mapping-pair updates, index-entry edits, bitmap bit changes, transaction state changes, and restart table dumps.
- `struct ntfs_log` is the in-memory replay context. It holds log geometry, restart area, page sizing, LSN conversion fields, current/oldest/last LSNs, open attribute table, client id, replay flags, restart candidates, and read-ahead state.
- `struct lcb` is a log cursor over one log record, including the LFS record header, client record payload, cursor mode, and ownership of allocated buffers.
- `struct OpenAttr` binds an open log-table entry to a copied attribute, a runlist, and an optional loaded `ntfs_inode`.
- Public entry points are `log_replay` and `check_index_header`; the rest are local helpers.

## Control Flow

Replay begins in `log_replay`. It allocates `struct ntfs_log`, derives usable page/file sizes with `norm_file_page`, allocates a single-page buffer, and searches for restart pages with `log_read_rst`. If no usable restart area exists and the file is uninitialized, it creates a fresh in-memory restart area; if restart pages exist, it chooses the newer valid copy, validates page geometry/version, copies or normalizes the restart area, determines log flags, and calls `last_log_lsn` to locate the true end of the log.

Restart-page and log-page reads use `read_log_page`, which reads through the `$LogFile` runlist, applies NTFS fixups unless the page is uninitialized, handles partial-page offsets through `one_page_buf`, and reports USA/BAAD errors. LSN math is centralized in `lsn_to_vbo`, `lsn_to_page_off`, `vbo_to_lsn`, `base_lsn`, `final_log_off`, and `next_log_lsn`.

After restart selection, `log_replay` locates the NTFS log client, reads the client restart record with `read_rst_area`, then reconstructs checkpoint tables. It reads and validates the transaction table, dirty-page table, attribute names, and open-attribute table using `read_log_rec_lcb`, `check_log_rec`, and `check_rstbl`. Version-zero table formats are converted to the in-memory format where needed.

The analysis pass starts at the checkpoint LSN and walks forward with `read_next_log_rec`. It updates the transaction table, tracks undo-next links, opens nonresident attributes into the open-attribute table, creates dirty-page entries for records that carry LCNs, handles hotfix and deleted-cluster records, and finds the earliest redo LSN from dirty pages and active transactions.

Before redo, the code reopens all attributes referenced by dirty pages. It resolves real inodes and attributes through `ntfs_iget5` and `ni_find_attr`; if an inode/attribute cannot be loaded, it creates a synthetic nonresident attribute so replay can still reason about mappings. Dirty-page LCNs are merged into the selected runlists and attribute sizes are expanded if needed.

The redo pass starts at the redo LSN and walks forward. For each dirty-page-affecting log record, it verifies the corresponding dirty-page table entry and mapping, trims redo length for deleted LCNs, skips no-op/control operations, then calls `do_action` with `rlsn` set to the record LSN. `do_action` loads either an MFT record or a nonresident attribute page, validates target structures, applies the logged modification, stamps the target record's LSN on redo, and writes the MFT record or attribute run back.

The undo pass scans active transactions. For each transaction with an undo-next LSN, it walks the undo chain and calls `do_action` with undo data and `rlsn == NULL`, then frees the transaction entry. Undo uses the same structural validation but does not update target LSNs.

At successful completion, replay updates the MFT mirror, clears `NTFS_FLAGS_NEED_REPLAY`, and, when not read-only, writes two clean restart pages with no active client. Cleanup closes open attributes, releases inodes and runlists, frees tables/buffers, preserves need-replay on errors, and converts `-EROFS` into a nonfatal result.

## Dependencies

The file depends on NTFS3 disk I/O and metadata helpers: `ntfs_read_run_nb_ra`, `ntfs_read_run_nb`, `ntfs_sb_write_run`, `ntfs_fix_post_read`, `ntfs_fix_pre_write`, `mi_get`, `mi_put`, `mi_write`, `mi_format_new`, `ntfs_iget5`, `ni_find_attr`, runlist helpers, bitmap bit operations, MFT mirror updates, dirty-state helpers, and record signature helpers.

Kernel dependencies include slab allocation, random open-log-count generation, inode cache lookup, read-only superblock checks, little-endian conversion helpers, and block/page sizing utilities.

## Integration Points

- Mount/recovery code calls `log_replay` for the `$LogFile` inode and receives an `initialized` signal for uninitialized log files.
- MFT and index validation routines protect `do_action` before modifying records loaded from disk or cache.
- `frecord.c` integration appears when replay resolves open attributes through loaded NTFS inodes and their runlists.
- Superblock flags `NTFS_FLAGS_NEED_REPLAY` and dirty/error state communicate recovery status to the rest of the filesystem.
- Redo/undo writes use the same lower-level run and MFT record write helpers used by normal filesystem operations.
- MFT mirror update at the end reconnects replay to core NTFS metadata redundancy.

## Risks

- Replay applies untrusted on-disk log data. Any missing length, alignment, offset, or signature validation can become memory corruption or disk corruption.
- LSN wraparound, tail-copy handling, multi-page log records, and partial I/O recovery are complex; an incorrect last-LSN decision can skip required redo or replay stale records.
- Restart-table conversion from older formats uses packed on-disk layouts and can be fragile if lengths are inconsistent.
- `do_action` handles many operation types with shared pointer arithmetic. Each operation has different invariants for MFT records, resident attributes, nonresident buffers, index roots, index allocations, and bitmaps.
- Synthetic attributes allow replay to continue when real metadata cannot be opened, but they also mean some changes can be skipped or only partially represented.
- Read-only mounts leave `NTFS_FLAGS_NEED_REPLAY` set but return success for `-EROFS`; callers must interpret the flag rather than only the return code.
- Dirty/error state is set when replay detects suspicious target structures, so later mount behavior depends on consistent propagation of `log->set_dirty`.

## Test/Build Signals

- Build signal is normal NTFS3 compilation; there are no feature macros around the core replay path.
- Recovery tests should cover clean logs, uninitialized logs, two restart pages with different LSNs, CHKD restart signatures, version 1.0/1.1/2.0 logs, wrapped logs, tail-copy recovery, multi-page records, and single-page-I/O mode.
- Replay behavior should be validated with crash images containing dirty MFT records, dirty index buffers, mapping-pair updates, bitmap changes, deleted dirty clusters, committed transactions, and active transactions requiring undo.
- Corruption tests should target malformed restart tables, invalid client lists, bad update-sequence arrays, malformed MFT/index records, out-of-bounds redo/undo offsets, unsupported log versions, and missing open attributes.
- Read-only replay tests should confirm that required replay is detected and flagged without writing restart pages.
