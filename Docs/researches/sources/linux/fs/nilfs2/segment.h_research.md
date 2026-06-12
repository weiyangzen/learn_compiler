# Research: sources/linux/fs/nilfs2/segment.h

## Purpose

`segment.h` declares the recovery state and segment-constructor state shared by NILFS recovery, superblock management, garbage collection, and writeback code. It also exposes public entry points for constructing segments, cleaning segments, attaching/detaching the log writer, and reading/searching recovery logs.

## Important APIs/Data Structures

- `struct nilfs_recovery_info` records mount-time recovery state: latest super root, checkpoint number, roll-forward range, used segments, last partial segment, sequence, current segment, and next segment.
- Recovery flags distinguish super-root update recovery from roll-forward completion.
- `struct nilfs_cstage` stores collection stage count, stage flags, and iterator pointers for dirty files and GC inodes.
- `struct nilfs_segsum_pointer` points into a segment summary buffer and byte offset.
- `struct nilfs_sc_info` is the full segment-constructor context, including:
  - superblock and root
  - dirty file, GC inode, and deferred-iput lists
  - free-segment vector
  - dsync target range
  - segment-buffer lists and current buffer
  - segment-summary cursors and block counters
  - checkpoint/time/flag state
  - request wait queues, sequence counters, timer, and daemon task
- Constructor flags track dirty metadata, unclosed logical segments, recent super-root writes, prior flush pressure, and checkpoint deltas.
- Public APIs include transaction-construction helpers, cleaning, log-writer lifecycle, recovery search/salvage, and segment-list disposal.

## Control Flow

`super.c` and recovery code use the recovery declarations to find and apply the latest consistent log state. `segment.c` initializes `struct nilfs_sc_info`, runs staged collection, submits segment buffers, services background requests, and tears the writer down through the prototypes declared here.

The stage object in `struct nilfs_sc_info` allows collection to stop on full segments or errors and resume from the correct dirty-file, GC, or metadata stage on retry.

## Dependencies

This header includes Linux types, filesystem, buffer-head, and workqueue types plus the listed `nilfs.h`. It references `struct nilfs_root`, `struct nilfs_segment_buffer`, `struct nilfs_argv`, and `struct the_nilfs` through declarations and included headers.

## Integration Points

- `segment.c` is the primary implementation user of `struct nilfs_sc_info`.
- `recovery.c` fills and consumes `struct nilfs_recovery_info`.
- `super.c` calls recovery and log-writer functions declared here during mount, sync, resize, remount, and unmount.
- `sufile.c` is driven by segment-constructor cleanup and recovery routines through functions declared in `sufile.h`.
- `nilfs.h` exposes transaction APIs that are implemented in `segment.c` and conceptually tied to this header's constructor state.

## Risks

- `struct nilfs_sc_info` mixes long-lived daemon state with per-construction state. Initialization and cleanup must reset the correct fields without erasing pending requests.
- Request sequence counters are 32-bit and compared with wrap-aware helpers in `segment.c`; users should not compare them directly.
- Collection stage pointers are raw `nilfs_inode_info` pointers into lists and are only meaningful while the corresponding lists remain stable.
- `sc_freesegs` points to caller-provided storage during GC; lifetime must cover `nilfs_clean_segments()`.
- Recovery fields must be initialized before scanning. A stale `ri_lsegs_start` or `ri_used_segments` list would misdirect roll-forward.

## Test/Build Signals

- Build success validates structure fields used across recovery, segment construction, and superblock code.
- Runtime signals include correct log-writer startup/shutdown, no stuck `sc_wait_request` waiters, and recovery info producing valid current segment cursors.
- GC and fsync tests exercise the dsync fields, free-segment fields, and collection-stage retry state.
