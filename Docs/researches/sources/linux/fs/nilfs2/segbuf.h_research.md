# Research: sources/linux/fs/nilfs2/segbuf.h

## Purpose

`segbuf.h` declares the in-memory segment-summary and segment-buffer structures plus helper macros and APIs for managing lists of logs. It is the shared contract between segment construction, BIO writeout, and recovery-aware log formatting.

## Important APIs/Data Structures

- `struct nilfs_segsum_info` stores the in-memory representation of a segment summary: flags, file/block counts, summary byte counts, sequence number, checkpoint number, creation time, and next-segment block.
- `struct nilfs_segment_buffer` stores mapping information for a partial segment, lists of summary and payload buffers, optional super-root buffer, BIO completion state, and I/O error state.
- Segment-buffer list macros provide first/last/next/previous access and before-target iteration.
- Buffer list macros provide first/next buffer access for summary or payload lists.
- Public APIs allocate, free, map, continue-map, set next segment, reset, extend summary, extend payload, fill summaries, clear/truncate/write/wait/destroy logs, and add checksums.
- Inline helpers:
  - `nilfs_segbuf_simplex()` tests whether a segment starts and ends a logical log.
  - `nilfs_segbuf_empty()` tests whether only summary blocks exist.
  - `nilfs_segbuf_add_segsum_buffer()`, `nilfs_segbuf_add_payload_buffer()`, and `nilfs_segbuf_add_file_buffer()` append buffers and update counts.

## Control Flow

Segment construction creates and maps one or more segment buffers. It resets each buffer, appends summary blocks as the segment summary grows, appends payload buffers for file blocks and a super root, fills the raw segment summary, prepares checksums, submits logs, waits for completion, and finally truncates/destroys log lists.

The inline add helpers are part of the control flow because they maintain `nblocks`, `nsumblk`, and `nfileblk`, which later drive CRC ranges, recovery validation, sufile live-block accounting, and segment-summary parsing.

## Dependencies

The header includes Linux filesystem, buffer-head, BIO, and completion types. It refers to `struct the_nilfs` and uses on-disk NILFS segment-summary concepts through fields consumed by `segbuf.c`, `segment.c`, and `recovery.c`.

## Integration Points

- `segbuf.c` implements the declared APIs and uses the layout directly for BIO completion.
- `segment.c` uses the structures as its write staging area and updates `sb_sum` while collecting dirty blocks.
- `recovery.c` reads segment summaries that should match the format filled through this interface.
- `super.c` initializes the slab cache declared as `nilfs_segbuf_cachep`.

## Risks

- Counts in `sb_sum` are manually maintained by inline helpers. Direct list manipulation without count updates would corrupt log summaries.
- The same `b_assoc_buffers` list node is used for segment-buffer membership, so a buffer cannot safely be on another associated-buffer list at the same time.
- The optional `sb_super_root` is also part of `sb_payload_buffers`; code must stop or special-case it where file payloads are expected.
- `nilfs_segbuf_empty()` treats a log with only summary blocks as empty; segment construction relies on this to avoid writing useless logs.

## Test/Build Signals

- Build signals validate all users agree on `struct nilfs_segment_buffer` and list macro field names.
- Runtime signals include correct `ss_nblocks`, `ss_nfinfo`, `ss_sumbytes`, and `ss_next` values in written logs.
- Recovery checksum and segment-summary parsing are indirect tests that segment-buffer counts and ordering stayed consistent.
