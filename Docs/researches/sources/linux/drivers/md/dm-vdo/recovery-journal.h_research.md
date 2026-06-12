# Research: sources/linux/drivers/md/dm-vdo/recovery-journal.h

## Purpose

`recovery-journal.h` defines the public recovery-journal interface and the core in-memory structures used by the dm-vdo recovery journal implementation. Its documentation explains the journal's role as a circular on-disk log of block-map and reference-count changes that are not yet stable in their final metadata homes. The header also documents the single journal-thread model, in-memory tail-block buffering, commit waiters, and lock-counter scheme used to prevent premature journal block reaping.

The header is not just a narrow API declaration file; it exposes the full `struct recovery_journal`, `struct recovery_journal_block`, and `struct lock_counter` layouts so related dm-vdo subsystems can embed or inspect journal state where needed.

## Important APIs/Data Structures

`enum vdo_zone_type` identifies the owner class for journal block references: admin, journal, logical, or physical. Logical zones correspond to block-map/cache users; physical zones correspond to slab/depot users; the journal zone tracks per-entry and per-block locks created by journal entry assignment and block writes.

`struct lock_counter` contains all lock counters for on-disk journal blocks. It stores zone counts for logical and physical zones, journal-zone counters and decrement counters, and per-zone/per-lock arrays for logical and physical references. Its embedded completion is launched when a block may have become reapable.

`struct recovery_journal_block` models an in-memory journal tail block. It has list links for free/active lists, a write waiter for the pending-write queue, the owning journal, the current packed sector pointer, the write VIO, sequence/ring block identifiers, commit state, entry counters, and separate wait queues for VIOs waiting to be encoded versus VIOs waiting for durable commit.

`struct recovery_journal` is the central journal object. Important fields include:

- Thread and integration pointers: `thread_id`, `depot`, `block_map`.
- Entry queues and state: `entry_waiters`, `available_space`, `pending_decrement_count`, `adding_entries`, `state`, `reaping`.
- Ring position and recovery boundaries: `origin`, `block_map_head`, `slab_journal_head`, `last_write_acknowledged`, `tail`, `append_point`, `commit_point`.
- Format/state identity: `nonce`, `recovery_count`, `entries_per_block`.
- Tail buffers: `free_tail_blocks`, `active_tail_blocks`, `active_block`, `pending_writes`.
- Reap bookkeeping: block-map and slab-journal reap heads plus their ring block numbers.
- I/O/statistics/accounting: `flush_vio`, `size`, `logical_blocks_used`, `block_map_data_blocks`, `pending_write_count`, `slab_journal_commit_threshold`, `events`, and `lock_counter`.

The inline helper `vdo_get_recovery_journal_block_number()` maps a sequence number to a ring block number through the power-of-two journal size. `vdo_compute_recovery_journal_check_byte()` derives the per-wrap check byte used to validate sectors against the expected sequence trip around the ring.

Public functions declare construction/destruction, post-repair initialization, state recording, opening, entry addition, reference acquisition/release, drain/resume, logical/block-map usage queries, and statistics dumping.

## Control Flow

The header's documented control model is:

1. The on-disk journal is a circular sequence-numbered log. `head` is the oldest active block, `tail` is the half-open interval end, and `active` is the block receiving entries. The implementation stores separate block-map and slab-journal heads because these consumers can release journal dependencies at different rates.
2. Runtime writes use a smaller pool of in-memory tail buffers. Free blocks are on `free_tail_blocks`; blocks with entries are on `active_tail_blocks`; `active_block` receives new entries until full or committed.
3. VIOs adding entries are queued at the journal level, assigned to the active block, then moved from a block's `entry_waiters` to `commit_waiters` when entries are encoded into the packed write buffer. They resume only after the write completes.
4. Lock counters tie journal lifetime to downstream metadata persistence. New sequence numbers and entries add journal-zone references; block-map pages and slab journal state add logical/physical references. The head advances only when counters indicate no active dependency remains.
5. Draining and saving require the journal to stop adding entries, flush or reject waiters, suspend lock notifications, and reach a state where no active I/O or reap is in progress.

## Dependencies

The header includes kernel list support and dm-vdo headers for numeric types, admin state, constants, encodings, flush/statistics structures, opaque subsystem types, and wait queues. It depends on type definitions for `struct vdo`, `struct partition`, `struct slab_depot`, `struct block_map`, `struct data_vio`, `struct vdo_completion`, `struct recovery_journal_state_7_0`, `struct recovery_journal_statistics`, `struct vio`, `struct packed_journal_sector`, and `struct journal_point`.

It also relies on constants and encoding helpers such as `VDO_BLOCK_SIZE`, `VDO_SECTORS_PER_BLOCK`, `RECOVERY_JOURNAL_ENTRIES_PER_BLOCK`, and `vdo_compute_recovery_journal_block_number()`.

## Integration Points

`recovery-journal.c` implements the declarations and owns the detailed logic. `repair.c` consumes the same structures and inline helpers to parse the on-disk journal and initialize the journal after recovery. `block-map.c` uses reference APIs to prevent journal reaping while cached block-map pages contain unflushed updates. `slab-depot.c` uses reference APIs and recovery heads for slab journal recovery. `data-vio.c` and `block-map.c` add recovery entries during write/remapping workflows. `dm-vdo-target.c` uses the drain/resume/repair/open lifecycle APIs during load, suspend, save, and shutdown.

Because the header exposes structure layouts, changes to fields are cross-module ABI changes within the dm-vdo implementation even when function signatures stay stable.

## Risks

The header's structure exposure increases coupling. Callers can depend on internal fields such as sequence heads, counters, or wait queues, making refactors risky unless all in-tree users are checked.

The inline ring-block mapping assumes the journal size is a power of two, as stated in the comment. If configuration validation elsewhere changes or permits non-power-of-two sizes, the low-bit modulus assumption can break.

The check-byte computation uses the sequence wrap count and sets the high bit. Recovery-sector validation depends on this staying consistent with the packing/parsing code in `encodings` and `repair.c`.

Counter array dimensions depend on journal size and logical/physical zone counts. Any mismatch between allocation, indexing, and zone-type usage can corrupt adjacent counters or produce false reaping decisions.

## Test/Build Signals

Build coverage should catch type/signature mismatches across `recovery-journal.c`, `repair.c`, `block-map.c`, `slab-depot.c`, `data-vio.c`, and `dm-vdo-target.c`. Static analysis should focus on array indexing in `lock_counter` users, use of exposed structure fields across modules, and `__must_check` return-value handling for decode/statistics/state functions.

Runtime tests should validate journal block-number mapping, check-byte validation over multiple ring wraps, reference acquire/release across logical and physical zones, drain/resume API behavior, and compatibility between recorded `recovery_journal_state_7_0` and subsequent repair parsing.
