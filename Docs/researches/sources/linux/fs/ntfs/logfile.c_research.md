# Research: sources/linux/fs/ntfs/logfile.c

## Purpose

`logfile.c` checks and empties the NTFS `$LogFile` journal during mount/recovery-related flows. It validates restart page headers, restart areas, log client arrays, chooses the newest valid restart page, recognizes empty journals, and clears a clean journal's on-disk data when requested.

The implementation does not replay log records. It focuses on consistency checks for restart pages and safe journal emptying.

## Important APIs/Data Structures

- Exported functions:
  - `ntfs_check_logfile(struct inode *log_vi, struct restart_page_header **rp)`
  - `ntfs_empty_logfile(struct inode *log_vi)`
- Internal validators:
  - `ntfs_check_restart_page_header()`
  - `ntfs_check_restart_area()`
  - `ntfs_check_log_client_array()`
  - `ntfs_check_and_load_restart_page()`
- Key structures come from `logfile.h`: `struct restart_page_header`, `struct restart_area`, and `struct log_client_record`.
- Magic checks from `layout.h` identify `RSTR`, `RCRD`, `CHKD`, and empty records.
- MST deprotection uses `post_read_mst_fixup()` after a full restart page is copied.

## Control Flow

Restart page validation:

1. `ntfs_check_restart_page_header()` verifies system/log page sizes, restart page position, supported version 1.1, USA count/offset unless chkdsk removed protection, restart-area offset alignment/bounds, and valid `chkdsk_lsn` usage.
2. `ntfs_check_restart_area()` validates safe access to the restart area, client array offset and length, list head indexes, sequence-number bit calculation from file size, and 8-byte alignment of log-record header/data offsets.
3. `ntfs_check_log_client_array()` walks free and in-use client lists, checking bounds, list length, and first-record `prev_client`.
4. `ntfs_check_and_load_restart_page()` combines those checks, copies the whole restart page into a temporary buffer, applies MST fixups when applicable, optionally validates client arrays, and returns either `current_lsn` or `chkdsk_lsn`.

Logfile check:

1. `ntfs_check_logfile()` exits early if the volume already records the LogFile as empty.
2. It clamps file size to `MaxLogFileSize`, chooses a log-page scan size, aligns size down, and rejects too-small logs.
3. It scans possible page-start positions for restart pages, empty records, or log record pages.
4. It loads up to two valid restart pages and records their LSNs.
5. If all scanned records are empty, it sets the volume LogFile-empty state and succeeds.
6. If no valid restart page exists in a non-empty file, it fails.
7. If two restart pages exist, it keeps the one with the higher LSN and frees the other.

Logfile emptying:

1. `ntfs_empty_logfile()` returns early if the volume is already marked empty.
2. It computes the initialized VCN range under `log_ni->size_lock`.
3. It truncates cached LogFile pages and locks the runlist for writing.
4. It maps runlist fragments as needed, then walks real LCN runs covering initialized data.
5. It writes empty buffers through the LogFile data clusters by hand because mount may still be in progress.
6. On success it marks the volume LogFile-empty state; on errors it reports failures and returns false.

## Dependencies

- Includes `<linux/blkdev.h>`, `attrib.h`, `logfile.h`, and `ntfs.h`.
- Uses page-cache folios, `kmap_local_folio()`, `read_mapping_folio()`, `truncate_inode_pages()`, and buffer/block-device helpers.
- Uses volume state helpers such as `NVolLogFileEmpty()` and `NVolSetLogFileEmpty()`.
- Uses inode conversion and NTFS inode fields via `NTFS_I()`, `size_lock`, `initialized_size`, `runlist`, and `vol`.
- Uses runlist mapping via `ntfs_map_runlist_nolock()`.
- Uses MST fixup logic through `post_read_mst_fixup()`.

## Integration Points

- Mount/recovery code can call `ntfs_check_logfile()` to determine whether `$LogFile` restart pages are structurally valid and to get a copy of the current restart page.
- Clean-log handling can call `ntfs_empty_logfile()` after consistency and cleanliness checks.
- `layout.h` supplies magic predicates and record layout assumptions.
- `logfile.h` supplies the disk layout and constants for restart pages and client records.
- Volume flags communicate the "log file is empty" state to later mount or journal-handling code.

## Risks

- The code supports LogFile version 1.1 only; other versions are rejected unless higher-level logic reinitializes a clean journal.
- The scan loop jumps over possible page sizes and stops on log record pages; malformed logs could hide valid restart pages in unexpected positions.
- MST fixup handling has a special case for restart-area data contained before the first protected word; incorrect bounds checks could accept corrupt data.
- `ntfs_check_logfile()` returns a heap buffer through `rp`; callers must free it with `kvfree()`.
- Emptying the journal manually during mount bypasses higher-level attribute write helpers; failures can leave partially cleared journal data.
- Runlist mapping and raw cluster writes must respect initialized size and sparse/unmapped runlist entries.

## Test/Build Signals

- Build signals include compatibility with folio APIs, MST helpers, and the structures declared in `logfile.h`.
- Check tests should include valid dual restart pages, second page newer than first, chkdsk-modified restart pages, empty logs, too-small logs, invalid USA counts/offsets, unsupported versions, bad client-list loops, and inconsistent sequence-number bits.
- Emptying tests should cover fragmented LogFile runlists, unmapped runlist fragments, initialized-size boundaries, I/O errors during raw clearing, and idempotent behavior after `NVolLogFileEmpty` is set.
