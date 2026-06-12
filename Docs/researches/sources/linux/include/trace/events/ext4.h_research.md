# Research: sources/linux/include/trace/events/ext4.h

## Purpose
This header defines the large `ext4` trace system covering ext4 inode lifecycle, write paths, delayed allocation, page/folio operations, multiblock allocation, block mapping, journaling, trimming, extent status, range operations, fsmap, errors, fast commit, and move-extent operations.

## Important APIs/data structures
Forward declarations expose ext4 internals to trace prototypes: allocation contexts/requests, extents, preallocation spaces, `struct ext4_inode_info`, `struct mpage_da_data`, `struct ext4_map_blocks`, `struct extent_status`, `struct ext4_fsmap`, and `struct partial_cluster`. `EXT4_I(inode)` recovers ext4-private inode state. Helper printers decode mballoc hints, map flags, buffer/map flags, free-block flags, extent status bits, fallocate modes, fast-commit ineligibility reasons, and allocation criteria. The event set includes inode events (`ext4_free_inode`, `ext4_allocate_inode`, `ext4_evict_inode`), write events (`ext4_write_begin`, `ext4_write_end`, `ext4_writepages`, delayed-allocation write-folio events), allocation/free events (`ext4_request_blocks`, `ext4_allocate_blocks`, `ext4_free_blocks`, `ext4_mballoc_*`), mapping and extent events (`ext4_ext_map_blocks_*`, `ext4_ind_map_blocks_*`, `ext4_ext_*`, `ext4_es_*`), journal events, fsmap/getfsmap events, fast-commit events, and error/shutdown/update events.

## Control flow
The header uses `DECLARE_EVENT_CLASS` heavily to keep related enter/exit events aligned. Most tracepoints snapshot device numbers, inode numbers, logical block ranges, physical block ranges, lengths, flags, and return codes. Enter/exit pairs surround writes, fallocate, truncate, extent conversion, map-blocks, remove-space, fast commit, and move-extent operations. Fast-commit events capture transaction IDs, inode sync transaction IDs, ineligibility counts, range tracking, replay tags, and cleanup state.

## Dependencies
Direct includes are `<linux/writeback.h>` and `<linux/tracepoint.h>`, but the tracepoints rely on many ext4 and jbd2 types and constants being visible from their includers. They also depend on VFS inode/superblock fields, writeback structures, folios, buffer-head status values, and trace enum registration.

## Integration points
These events are consumed throughout ext4 core, mballoc, extents, inode, fsmap, fast-commit, and journaling paths. They are the main observability contract for ext4 performance and correctness diagnosis, especially allocation decisions, delayed allocation accounting, extent-status cache behavior, and fast-commit eligibility.

## Risks
The file is tightly coupled to ext4 internal structure fields and constants. Changing ext4 allocation, extent, or fast-commit state requires careful tracepoint updates to preserve field meaning. Several events run on hot I/O and allocation paths, so payload size and dynamic formatting matter. Trace ABI consumers may depend on event names and field layouts even though the source is internal kernel code.

## Test/build signals
Build ext4 with tracing enabled and instantiate tracepoints via the normal kernel trace build to catch missing type/constant dependencies. Runtime signals include enabling `ext4:*` while running xfstests or targeted workloads for create/unlink, buffered writeback, delayed allocation, fallocate, punch/zero/collapse/insert range, fsync, trim, fsmap, fast commit replay/commit, and move extent.
