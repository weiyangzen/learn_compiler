# Research: sources/linux/include/trace/events/btrfs.h

## Purpose
This header defines a large `btrfs` trace system covering filesystem transactions, inode lifecycle, extent lookup/truncation, ordered extents, writeback, delayed refs, chunk allocation, copy-on-write, space reservation and flushing, free-space search, workqueues, qgroups, block groups, extent state bits, tree locking, raid56, and extent-map shrinking.

## Important APIs/Data Structures
It declares forward references for many Btrfs structures and defines symbolic tables for root types, reference types, flush actions/states, file extent types, qgroup reservation types, IO tree owners, block group flags, and extent flags. Shared macros `TP_STRUCT__entry_btrfs`, `TP_fast_assign_btrfs`, and `TP_printk_btrfs` add the filesystem UUID to most events. Event classes cover inodes, file extent items, ordered extents, writepages, delayed refs, chunks, reserved extents, reserve extents, workqueues, qgroup records, prelim refs, block groups, space info, tree locks, space updates, and raid56 bios.

## Control Flow
The header first exports enum values, then maps them to strings for print helpers. Tracepoints snapshot stable identifiers such as fsid, root id, inode, generation, logical/physical ranges, block group flags, qgroup ids, delayed-ref keys, workqueue pointers, space counters, lock timing, raid stripe identity, and shrinker cursor state. Many `DEFINE_EVENT` instances reuse class layouts for related lifecycle transitions.

## Dependencies
It includes `linux/writeback.h`, `linux/tracepoint.h`, and `trace/events/mmflags.h`, and depends on Btrfs internal structures and helpers at call sites.

## Integration Points
Btrfs code uses this namespace as a broad observability layer for allocation, metadata COW, qgroup accounting, reclaim, IO, locking, and raid diagnostics. The fsid prefix makes traces useful across multiple mounted filesystems.

## Risks
The trace ABI is broad and tooling-sensitive. Many events read deeply nested Btrfs internals, so call sites must hold objects stable. Counter events can be expensive if enabled in hot allocation or reclaim paths. Symbol tables must track evolving Btrfs enums.

## Test/Build Signals
Signals include successful generation of all `btrfs:*` events, exported enum format files, fsid-prefixed output, and runtime traces during transaction commit, extent allocation, qgroup reserve/update, tree locking, raid56 IO, and extent-map shrinker activity.
