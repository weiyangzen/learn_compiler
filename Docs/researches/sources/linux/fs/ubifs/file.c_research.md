# Research: sources/linux/fs/ubifs/file.c

## Purpose

`file.c` implements UBIFS regular-file, symlink, special-file, address-space, mmap, writeback, fsync, setattr, and time-update operations. It coordinates VFS folio state with UBIFS budgeting so dirty data has reserved flash space before writeback, while preserving crash-recovery invariants around inode size and data nodes.

## Important APIs/Data Structures

- Read path:
  - `read_block()`, `do_readpage()`, `populate_page()`, `ubifs_do_bulk_read()`, `ubifs_bulk_read()`, `ubifs_read_folio()`.
- Write path:
  - `ubifs_write_begin()`, `write_begin_slow()`, `allocate_budget()`, `ubifs_write_end()`, `do_writepage()`, `ubifs_writepage()`, `ubifs_writepages()`.
- Budget helpers:
  - `release_new_page_budget()`, `release_existing_page_budget()`, `cancel_budget()`.
- Attribute/time/sync:
  - `ubifs_setattr()`, `do_truncation()`, `do_setattr()`, `ubifs_fsync()`, `ubifs_update_time()`, `ubifs_write_iter()`.
- mmap/symlink:
  - `ubifs_vm_page_mkwrite()`, `ubifs_file_mmap_prepare()`, `ubifs_get_link()`, `ubifs_symlink_getattr()`.
- Published operation tables:
  - `ubifs_file_address_operations`.
  - `ubifs_file_inode_operations`.
  - `ubifs_symlink_inode_operations`.
  - `ubifs_file_operations`.
- Folio flags:
  - `folio->private` marks a dirty, budgeted UBIFS folio.
  - `PG_checked` marks folios that correspond to holes or require full new-page budgeting.

## Control Flow

Reads build data keys from inode number and logical block number. `read_block()` looks up a data node in TNC, treats `-ENOENT` as a hole, decrypts encrypted payloads, decompresses into the target folio, validates the decompressed length, and zero-fills partial blocks. `do_readpage()` iterates all UBIFS blocks covered by the folio and marks it uptodate on success. Sequential reads may switch to bulk-read after repeated adjacent pages; bulk-read fetches TNC keys and data nodes together, then `populate_page()` fills multiple folios.

Writes begin with `ubifs_write_begin()`, which locks/gets the folio, reads it if needed unless the write covers the full folio, and calls `allocate_budget()`. The fast path uses `UBIFS_BUDGET_REQ.fast`; on `-ENOSPC` it drops the folio lock and falls back to `write_begin_slow()`, which budgets before locking to avoid writeback deadlocks. `ubifs_write_end()` handles short-copy retry cases, attaches private state for newly dirty folios, increments dirty page counters, updates file size when appending, and marks the inode dirty.

Writeback uses `ubifs_writepage()`. It avoids writing folios wholly beyond current size, ensures the inode size has reached flash before writing pages beyond `synced_i_size`, zeroes the tail of straddling folios, then `do_writepage()` writes one or more UBIFS data nodes with `ubifs_jnl_write_data()`. After writeback, it releases the exact page budget, detaches private state, clears `PG_checked`, and decrements dirty page count.

Truncation to smaller size budgets for the inode, possible last-block rewrite, and a truncate node. It calls `truncate_setsize()`, writes a dirty partial last folio if needed, updates `ui_size` and timestamps under `ui_mutex`, and journals the truncate. Other setattr cases budget a dirty inode, apply attributes, mark the inode dirty, and optionally write synchronously.

`ubifs_fsync()` waits for file data, writes the inode when needed, and flushes write buffers for the inode. `ubifs_vm_page_mkwrite()` budgets before locking the folio for mmap writes, amends page budget after inspecting actual folio state, updates mtime/ctime if needed, and returns a locked stable folio.

## Dependencies

- VFS/page-cache APIs: folios, writeback iterators, dirty folio handling, truncate, mmap fault operations, generic file read/write/mmap helpers.
- UBIFS TNC and journal: `ubifs_tnc_lookup()`, `ubifs_tnc_get_bu_keys()`, `ubifs_tnc_bulk_read()`, `ubifs_jnl_write_data()`, `ubifs_jnl_truncate()`.
- Compression/encryption helpers from `compress.c` and `crypto.c`: `ubifs_decompress_folio()` and `ubifs_decrypt()`.
- UBIFS budgeting and inode state helpers: budget requests, page budget conversion/release, dirty inode budget release, `ui_mutex`, `ui_lock`, `synced_i_size`.
- fscrypt for file open and symlink resolution.
- Debug checks from `debug.h`.

## Integration Points

- `dir.c` assigns `ubifs_file_address_operations`, `ubifs_file_inode_operations`, `ubifs_file_operations`, and symlink ops to new inodes.
- The journal layer consumes folios and data keys to persist compressed/encrypted data nodes.
- The compression and crypto layers determine data-node payload sizes on read/write.
- Budgeting integrates with dirty folio lifecycle; missing a release or attach directly affects global free-space accounting.
- VFS writeback and mmap call into this file asynchronously relative to most inode-locking directory operations.

## Risks

- Budget state is encoded in folio private state and `PG_checked`; mismatches can leak or double-release reserved space.
- `write_begin()` fast-path fallback must release locks and restore `PG_checked` correctly to avoid deadlocks and stale folio state.
- Writeback must not persist data beyond the synchronized inode size without first writing the inode, or recovery can find indexed data past the on-flash file size.
- Truncation races with writeback are handled through `ui_size`, folio locks, and careful ordering; changes here are high risk.
- Bulk-read is opportunistic and suppresses errors by warning and falling back. It should not be treated as a correctness path.
- mmap writes budget before folio locking and then revalidate mapping/size; missing that revalidation would allow stale truncated pages to be dirtied.

## Test/Build Signals

- File I/O tests should include sparse reads/writes, full-folio writes, partial writes, appends, low-space write paths, writeback under memory pressure, and truncation while dirty pages exist.
- Encrypted and compressed file tests should verify data integrity through read, writeback, fsync, and remount.
- mmap tests should cover page faults, file truncation races, and out-of-space behavior returning `SIGBUS`.
- Recovery tests should target appends followed by writeback/commit/power cut to validate `synced_i_size` behavior.
- Debug builds should pass `dbg_check_synced_i_size()` and filesystem checks after stress workloads.
