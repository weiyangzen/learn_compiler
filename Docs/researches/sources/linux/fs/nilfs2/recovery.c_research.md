# Research: sources/linux/fs/nilfs2/recovery.c

## Purpose

`recovery.c` implements NILFS log recovery. It searches for the latest valid super root, validates segment summaries and checksums, records segments used after the last checkpoint, and optionally roll-forwards data-sync logs written after the latest checkpoint.

The recovery logic bridges mount-time superblock state with segment-constructor state, ensuring the filesystem resumes from a consistent checkpoint while salvaging recoverable synchronized data blocks.

## Important APIs/Data Structures

- Internal segment validation results distinguish valid logs from missing super roots, I/O failures, magic/sequence mismatches, checksum failures, and consistency failures.
- `struct nilfs_recovery_block` records a data block to salvage: inode number, physical block, virtual block, and file block offset.
- `nilfs_read_super_root_block()` reads and optionally CRC-checks a super-root block.
- `nilfs_search_super_root()` scans forward from the superblock's last partial segment to find the latest valid super root and fills `struct nilfs_recovery_info`.
- `nilfs_salvage_orphan_logs()` roll-forwards orphan data-sync logs after the latest checkpoint and writes a recovery segment when needed.
- `nilfs_dispose_segment_list()` frees segment lists collected during scanning.
- Helper layers include checksum computation, summary-item reading/skipping, data-sync log scanning, segment-list allocation, segment preparation, block copy, and roll-forward cleanup.

## Control Flow

Super-root search starts from `nilfs->ns_last_pseg` and `nilfs->ns_last_seq`, reads segment summaries, validates magic, sequence, block counts, and full-log CRC, and tracks whether scanning is following valid partial segments or has strayed. When it finds a super-root-bearing partial segment, it records checkpoint number, super-root block, segment offset, segment sequence, current and next segment numbers, timestamps, and log cursor fields in `the_nilfs`.

If newer non-super-root logical segments exist, recovery records their range. Roll-forward then scans those partial segments, accepting only data-sync logs without super roots, extracting per-file block records from segment summary finfo/binfo entries, and applying recovered data through normal page write-begin/end paths. Salvaged blocks are marked dirty so a subsequent segment construction writes them into a new consistent checkpoint.

When roll-forward succeeds, `nilfs_prepare_segment_for_recovery()` updates sufile state: frees the old next segment, scraps segments written after the latest super root, allocates a new segment, and advances segment sequence. `nilfs_salvage_orphan_logs()` attaches a checkpoint root, attaches the log writer, constructs a segment, then zeroes the starting block of the rolled-forward log if it shared the super-root segment.

## Dependencies

This file includes the listed `nilfs.h`, `segment.h`, `sufile.h`, `page.h`, and `segbuf.h`, plus Linux buffer, block device, swap, slab, and CRC helpers. It depends on `segment.h` for `struct nilfs_recovery_info` and log-writer entry points, on `sufile.h` for segment state repair, and on `nilfs.h` for checkpoint/root/inode and logging APIs.

## Integration Points

- `super.c` mounts through recovery state produced by `nilfs_search_super_root()` and uses `nilfs_salvage_orphan_logs()` when logs after the latest checkpoint can be recovered.
- `segment.c` is called to write the recovery result as a new segment and to attach/detach the log writer.
- `sufile.c` updates segment allocation/scrap/free state during recovery preparation.
- `page.c` and the generic write path are used to copy salvaged data into folios and dirty inodes.
- `segbuf.h` supplies log/segment structures and checksum context shared with segment writing.

## Risks

- Recovery trusts segment-summary structure after checksum validation; incorrect offset, `nfinfo`, or block-count handling can read wrong summary entries.
- Roll-forward accepts only data-sync logs and treats unexpected flags as confusion. Flag interpretation must match segment construction.
- Segment sequence and next-segment tracking are central. A wrong `nextnum` can make scanning jump to the wrong full segment.
- Sufile repair changes persistent allocation state before recovery segment construction; failures rely on mount-time teardown rather than fine-grained rollback.
- `nilfs_finish_roll_forward()` zeroes a block as post-cleaning. If this write fails, recovery has already completed and only warns.
- Salvage applies per-block writes to inodes from the recovered checkpoint. Errors on individual blocks are logged and the first error is returned.

## Test/Build Signals

- Build signals validate on-disk structure fields, endian conversions, and `struct nilfs_recovery_info` users.
- Mount tests should cover clean mount, unclean mount with latest valid super root, logs without super root, and corrupted summaries/checksums.
- Recovery-specific signals include "salvaged N blocks" messages, correct sufile segment state after recovery, and no dirty-file leaks on failed roll-forward.
- Fault-injection signals include `-EIO` from segment reads, checksum mismatches, missing super-root blocks, and allocation failures while building recovery lists.
