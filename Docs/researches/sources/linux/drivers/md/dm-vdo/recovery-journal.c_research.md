# Research: sources/linux/drivers/md/dm-vdo/recovery-journal.c

## Purpose

`recovery-journal.c` implements the runtime recovery journal for dm-vdo. The journal is a circular on-disk log of block-map and reference-count changes that have not yet become durable in the block map or slab journals. It amortizes metadata writes while preserving enough ordered information to recover after an unclean shutdown. The file owns journal allocation/teardown, open/resume/drain behavior, entry assignment, on-disk block writes, journal-head reaping, lock-counter accounting, read-only failure handling, and statistics/debug dumping.

The implementation assumes a single journal-zone thread for normal journal mutations. It combines that thread-affinity model with atomic counters used by logical and physical zones to prevent an on-disk journal block from being reclaimed while block-map pages, slab journals, or in-flight journal entries still depend on it.

## Important APIs/Data Structures

The main exported APIs are:

- `vdo_decode_recovery_journal()`: allocates and initializes a `struct recovery_journal` from decoded superblock state, the partition offset, nonce, recovery count, and journal size.
- `vdo_free_recovery_journal()`: releases lock-counter arrays, VIOs, block buffers, and the journal allocation.
- `vdo_initialize_recovery_journal_post_repair()`: resets journal sequence and usage counters after repair/recovery has found a new tail.
- `vdo_open_recovery_journal()`: attaches the slab depot and block map and moves the admin state to normal operation.
- `vdo_record_recovery_journal()`: produces `struct recovery_journal_state_7_0` for superblock persistence.
- `vdo_add_recovery_journal_entry()`: asynchronously adds a `data_vio` mapping change to the journal and releases the VIO only after its journal entry is durable.
- `vdo_acquire_recovery_journal_block_reference()`, `vdo_release_recovery_journal_block_reference()`, and `vdo_release_journal_entry_lock()`: maintain per-block references that gate journal reaping.
- `vdo_drain_recovery_journal()` and `vdo_resume_recovery_journal()`: integrate journal quiesce/save/resume with admin-state transitions.
- `vdo_get_recovery_journal_length()`, `vdo_get_recovery_journal_current_sequence_number()`, `vdo_get_journal_block_map_data_blocks_used()`, `vdo_get_recovery_journal_logical_blocks_used()`, and statistics helpers expose journal state to other subsystems.

The implementation centers on `struct recovery_journal`, declared in `recovery-journal.h`. Important fields used here include `tail`, `block_map_head`, `slab_journal_head`, `last_write_acknowledged`, `append_point`, `commit_point`, `available_space`, active/free block lists, `pending_writes`, `flush_vio`, usage counters, `state`, and `lock_counter`.

`struct recovery_journal_block` represents one in-memory tail buffer plus its write VIO. It tracks the disk sequence number, ring block number, active packed sector, entry totals, uncommitted/commit counts, write state, and VIO wait queues for entries waiting to be encoded and VIOs waiting for commit durability.

`struct lock_counter` stores all reaping guards. Journal-zone counters are split into `journal_counters` and atomic `journal_decrement_counts`; logical and physical zones use per-zone `u16` counters plus per-lock atomic zone-count summaries. `enum lock_counter_state` serializes reaping notifications with states for not-notifying, notifying, and suspended.

## Control Flow

Initialization starts in `vdo_decode_recovery_journal()`. It allocates the extended journal object with reserved in-memory tail blocks, initializes lists and wait queues, records partition origin/nonce/recovery count/size, computes usable journal length, sets the initial tail from decoded state, initializes journal head/tail/space state, creates each recovery block's VIO and data buffer, allocates lock-counter arrays, creates a flush-only VIO, registers a read-only listener, and ensures the journal thread exists.

Entry submission begins at `vdo_add_recovery_journal_entry()`. The caller must already be on the journal thread. The function rejects non-normal admin state and read-only mode, advances `append_point`, queues the `data_vio` on `journal->entry_waiters`, and calls `assign_entries()`. `assign_entries()` drains queued VIOs while `prepare_to_assign_entry()` can reserve space. Preparation checks global entry space, advances to a new in-memory block when the active block is full, refuses to overrun the on-disk ring, and initializes journal-zone lock counts for newly active blocks. `assign_entry()` records the `data_vio`'s journal point, updates logical/block-map usage counters, consumes journal space, queues the VIO on the block's `entry_waiters`, increments entry counters, and schedules full blocks for writing.

Writes are batched through `pending_writes` and `write_blocks()`. `write_blocks()` avoids issuing new work while another write is outstanding; otherwise it writes all queued full blocks and, if needed, the active partial block so waiters are not left without a future wakeup. `write_block()` encodes queued `data_vio` entries into packed journal sectors, moves waiters to `commit_waiters`, updates the packed header's reaping heads and entry count, marks the block committing, and submits a metadata write with flush and FUA. `complete_write()` records committed counts, updates `last_write_acknowledged`, wakes committed waiters in order, queues a rewrite if more entries accumulated in a now-full block, recycles fully committed blocks, restarts pending writes, and checks drain completion. Write or flush errors record metadata I/O errors and force VDO read-only mode before continuing cleanup.

Journal reaping is driven by lock-counter notifications. Releases from logical/physical/journal zones call `vdo_release_recovery_journal_block_reference()` or `vdo_release_journal_entry_lock()`. When a lock's last relevant reference disappears, the code transitions `lock_counter.state` to notifying and launches the lock-counter completion. `reap_recovery_journal_callback()` acknowledges the notification and calls `reap_recovery_journal()` unless the journal is quiescing. Reaping advances separate block-map and slab-journal reap heads until it finds a referenced block or catches up to the latest acknowledged write. If either head moves, it submits a flush VIO; `finish_reaping()` then commits the new heads, restores available entry space, clears `reaping`, possibly forces slab journal commits, resumes assignment, and rechecks drain completion.

Drain/resume flows are admin-state driven. `vdo_drain_recovery_journal()` starts draining through `vdo_start_draining()`, and `check_for_drain_complete()` waits until no reaping, no block waiters, no entry waiters, and a suspended lock counter. Saving additionally recycles the clean active block and asserts active lists are empty. Read-only mode releases waiters with errors and recycles eligible blocks. `vdo_resume_recovery_journal()` resumes only from quiescent state, handles saved-state reinitialization, resumes lock notifications, and rechecks for missed reaping work.

## Dependencies

This file depends on dm-vdo infrastructure for:

- Block map integration: `block-map.h` provides block-map era advancement and page-lock interactions through journal references.
- Data VIOs: `data-vio.h`, `vio.h`, and `io-submitter.h` provide asynchronous metadata I/O, completion callbacks, and waiter conversion.
- Encodings/constants: `encodings.h` and `constants.h` define packed recovery-journal headers, sectors, entries, block/sector sizes, entry capacities, metadata types, and journal operation encodings.
- Slab depot: `slab-depot.h` is used to force slab journal tail-block commits and to account physical-zone references.
- Admin/completion/wait queues: `admin-state.h`, `completion.h`, and `wait-queue.h` provide state transitions, callback execution, and VIO waiter queues.
- Kernel primitives: `linux/atomic.h`, `linux/bio.h`, lists, memory barriers, and BIO operation flags.

## Integration Points

`dm-vdo-target.c` opens, drains, resumes, and invokes repair around load/save lifecycle transitions. `block-map.c` and `data-vio.c` submit data VIO changes through `vdo_add_recovery_journal_entry()` and acquire/release block-map journal references as cached pages move their oldest journal dependencies. `slab-depot.c` acquires/releases physical-zone journal references for slab journal state and uses the journal heads as recovery boundaries. `repair.c` calls `vdo_initialize_recovery_journal_post_repair()` after parsing journal contents and replaying/rebuilding metadata.

The on-disk format written here is consumed directly by `repair.c`: packed block headers record nonce, recovery count, sequence number, usage counters, and reaping heads; packed sectors include check bytes, recovery counts, entry counts, and packed recovery entries.

## Risks

The reaping logic is highly sensitive to memory ordering and counter correctness. Underflow/overflow assertions exist, but lost counter transitions could prematurely reclaim journal blocks or stall reaping. The comments note barrier compatibility with an older CAS/atomic-add design, so changes to counter updates need careful concurrency review.

Sequence-number and ring-space invariants are critical. `set_journal_tail()` forces read-only mode near the slab-journal sequence limit, and `prepare_to_assign_entry()` refuses to overrun the on-disk ring, but off-by-one mistakes around `tail`, `last_write_acknowledged`, and the half-open active interval could corrupt recovery boundaries.

Write ordering relies on every journal commit using flush plus FUA so referenced data is stable before the journal entry allows old mappings to be overwritten. Removing or weakening those flags would be a data-integrity regression.

Read-only and drain paths intentionally wake waiters with errors and recycle partial state. Those paths interleave with write completion and reaping callbacks, so they are riskier than the normal append/write path.

The in-memory tail-block count is fixed by `RECOVERY_JOURNAL_RESERVED_BLOCKS`, not the on-disk journal size. Changes to `MAXIMUM_VDO_USER_VIOS`, entries per block, or reservation policy affect deadlock avoidance and journal-space pressure.

## Test/Build Signals

Compile-time signals include `BUILD_BUG_ON()` validating that `RECOVERY_JOURNAL_ENTRIES_PER_BLOCK` fits the packed block layout, `__must_check` annotations on important helpers, and type coverage through the kernel build. Runtime assertions check thread affinity, counter underflow/overflow, ordered commit-waiter release, active-list invariants, and clean saved-state conditions.

Behavioral tests should cover clean append/commit, partial-block commits, full-block batching, reaping after block-map and slab references release, disk-full waiting, read-only transition on write/flush failure, drain/save/resume state transitions, journal recording for saved versus unsaved states, and recovery after torn or partially committed journal blocks using `repair.c`.

Useful integration signals are successful dm-vdo module builds, metadata I/O tests that verify flush/FUA ordering, dirty-load recovery tests, forced read-only/rebuild tests, and stress tests with concurrent logical/physical zone reference acquisition and release.
