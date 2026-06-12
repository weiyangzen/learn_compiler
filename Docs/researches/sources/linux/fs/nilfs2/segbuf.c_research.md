# Research: sources/linux/fs/nilfs2/segbuf.c

## Purpose

`segbuf.c` implements NILFS segment-buffer allocation, mapping, summary/payload buffer management, checksum insertion, BIO submission, and completion waiting. It is the I/O packaging layer used by the segment constructor after dirty buffers have been collected and assigned physical log block numbers.

## Important APIs/Data Structures

- `struct nilfs_write_info` tracks active BIO state: target NILFS object, current BIO, submitted block range, remaining blocks, vector limits, and starting block.
- `nilfs_segbuf_new()` and `nilfs_segbuf_free()` allocate/free segment buffers from `nilfs_segbuf_cachep`.
- `nilfs_segbuf_map()` maps a buffer to a full segment and partial-segment offset.
- `nilfs_segbuf_map_cont()` maps a buffer as a continuation after a previous partial segment.
- `nilfs_segbuf_set_next_segnum()` records the next segment number and disk block.
- `nilfs_segbuf_extend_segsum()` allocates a segment-summary block.
- `nilfs_segbuf_extend_payload()` allocates a payload block.
- `nilfs_segbuf_reset()` initializes summary counters, flags, creation time, and checkpoint number.
- `nilfs_segbuf_fill_in_segsum()` writes the raw on-disk segment summary header.
- `nilfs_add_checksums_on_logs()` fills super-root, summary, and full-data CRCs.
- Log-list helpers clear, truncate, write, wait, and destroy segment buffers.

## Control Flow

Segment construction allocates a `nilfs_segment_buffer`, maps it to a segment region, resets it, appends summary buffers, and then appends payload buffers. Before writeout, the constructor fills raw segment-summary fields and asks this file to compute CRCs over the summary, payload, and optional super root.

Writeout initializes a `nilfs_write_info`, iterates summary buffers followed by payload buffers, packs folio ranges into BIOs, submits full BIOs as needed, and marks the last BIO synchronous. Completion callbacks increment the segment buffer's error counter on failure and signal a completion. `nilfs_segbuf_wait()` waits for all submitted BIOs and converts recorded write errors to `-EIO`.

Clearing or truncating logs releases associated buffers and frees segment-buffer objects. The buffer lists use `b_assoc_buffers` as the link field.

## Dependencies

This file includes the listed `page.h` and `segbuf.h`, plus Linux buffer-head, writeback, CRC, backing-device, BIO, and slab infrastructure. It depends on `segbuf.h` for segment-buffer layout and list macros, and on `page.h` for folio offsets and buffer state interactions.

## Integration Points

- `segment.c` constructs segment buffers, adds file/super-root buffers, fills segment summaries, prepares writeback state, calls `nilfs_write_logs()`, and waits through `nilfs_wait_on_logs()`.
- `recovery.c` validates logs using the same checksum conventions this file writes.
- `super.c` creates and destroys the segment-buffer slab cache.
- `segbuf.h` exposes inline add-buffer helpers that maintain summary block and payload block counts consumed by this file.

## Risks

- BIO construction assumes all segment buffers are written sequentially from `sb_pseg_start` in summary-then-payload order. List order corruption would write bad logs.
- `nilfs_segbuf_submit_bh()` assumes `bio_add_folio()` failure means the current BIO is full and retries after submission.
- Completion accounting uses `sb_nbio` and a single completion object; incorrect increment/decrement would leave waiters stuck or finish early.
- CRC calculations map payload folios and assume block sizes are not larger than page size.
- Segment-summary and data checksums intentionally skip different fields. Any mismatch with recovery validation causes mount-time rejection.
- Buffer lifetime is managed by list release and `brelse()`. Missing `get_bh()` before list insertion would lead to use-after-free.

## Test/Build Signals

- Build success validates BIO API usage, CRC field access, and `struct nilfs_segment_buffer` layout.
- Runtime signals include successful log writes, matching recovery CRC validation, and clean completion with `sb_nbio` returning to zero.
- Fault signals include `nilfs_err()` messages for I/O errors writing logs and segment-constructor abort paths cleaning incomplete buffers.
- Stress tests should cover multi-BIO logs, logs with multiple summary blocks, logs with super roots, and write errors on later segment buffers.
