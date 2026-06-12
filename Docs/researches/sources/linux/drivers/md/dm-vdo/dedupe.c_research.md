# Research: sources/linux/drivers/md/dm-vdo/dedupe.c

## Purpose

`dedupe.c` implements the dm-vdo write deduplication coordinator. It manages per-hash-zone `hash_lock` state machines, UDS index queries and updates, duplicate PBN locking, data verification, concurrent duplicate writers, timeout handling for slow UDS operations, and administrative open/close/suspend/resume behavior for the dedupe index.

The module is performance-critical but optional for correctness: when dedupe index work times out, contexts are exhausted, advice is invalid, or dedupe is disabled, data VIOs continue down the normal write path.

## Important APIs and Data Structures

- `struct hash_lock` is the central per-record-name state object. It stores the UDS record name, waiters, reference counts, state, advice-update flags, verified duplicate location, duplicate PBN lock, current agent, and lock-map registration flag.
- `enum hash_lock_state` defines the state machine: `INITIALIZING`, `QUERYING`, `WRITING`, `UPDATING`, `LOCKING`, `VERIFYING`, `DEDUPING`, `UNLOCKING`, and `BYPASSING`.
- `struct hash_zones` owns the UDS index session, global dedupe state, ratelimited timeout accounting, action manager, and an array of `struct hash_zone`.
- `struct hash_zone`, declared in `dedupe.h`, owns one hash-thread queue, one lock map, a lock pool, dedupe-context lists, timeout timer, and per-zone statistics.
- `struct dedupe_context`, declared in `dedupe.h`, wraps one `uds_request` so timed-out UDS requests can safely complete later without reusing caller-owned request storage.
- Public entry points include `vdo_acquire_hash_lock()`, `vdo_continue_hash_lock()`, `vdo_release_hash_lock()`, `vdo_clean_failed_hash_lock()`, `vdo_share_compressed_write_lock()`, `vdo_make_hash_zones()`, `vdo_free_hash_zones()`, `vdo_drain_hash_zones()`, `vdo_resume_hash_zones()`, `vdo_get_dedupe_statistics()`, `vdo_dump_hash_zones()`, `vdo_message_dedupe_index()`, and dedupe timeout setters.

## Control Flow

The normal new-data path is `vdo_acquire_hash_lock()` to `start_querying()` to `finish_querying()` to `start_writing()` and then `vdo_continue_hash_lock()` to `finish_writing()`. If no waiter and no advice update or duplicate lock is needed, the lock enters `BYPASSING` and `vdo_release_hash_lock()` eventually removes it from the lock map and returns it to the pool.

The valid-advice path starts with `decode_uds_advice()`, then `start_locking()` sends the agent to the duplicate physical zone. `lock_duplicate_pbn()` obtains a read lock, reserves/provisions reference-count capacity if needed, and returns to `finish_locking()`. `start_verifying()` reads the candidate PBN, optionally decompresses it, compares it with the agent data, and `finish_verifying()` either enters `DEDUPING` or unlocks stale advice and writes a new copy.

`DEDUPING` is the shared state: `start_deduping()` clears the exclusive agent, launches the agent and waiters in parallel against the verified duplicate PBN, and may fork a new hash lock if reference-count increments run out. `finish_deduping()` makes the final holder the exclusive agent again so the lock can update UDS or release the duplicate PBN lock.

UDS operations flow through `query_index()`, `acquire_context()`, `prepare_uds_request()`, and `uds_launch_request()`. `finish_index_operation()` is the UDS callback. Fast completions return the requestor to the hash zone; timed-out completions are funneled to `timed_out_complete` for later reuse.

Timeouts are driven by a per-zone `timer_list`. `start_expiration_timer()` arms it; `timeout_index_operations()` queues hash-zone work; `timeout_index_operations_callback()` marks old pending contexts timed out, detaches them from VIOs, continues those VIOs without dedupe, and reports counters.

Administrative state uses the `hash_zones` lock and `admin_state`. `vdo_start_dedupe_index()` and `vdo_message_dedupe_index()` set index targets. `change_dedupe_state()` opens or closes UDS until target state is reached. Suspend drains the index and all zones; resume restores the UDS session backing device and reopens or leaves the index closed based on the active device config.

## Dependencies

This file depends on kernel primitives (`atomic`, `jiffies`, `list`, `ratelimit`, `spinlock`, `timer`) and VDO subsystems: completions, data VIOs, int maps, packer/compression, physical-zone PBN locks, slab depot/reference counts, action manager/admin state, wait queues, statistics, logging, memory allocation, and UDS indexer APIs.

It assumes hash-lock fields are mutated only on the owning hash-zone thread except for explicitly atomic context/timer state and spinlock-protected global index state. Duplicate PBN lock operations must run on the physical zone that owns the PBN.

## Integration Points

- Write path: data VIO code calls `vdo_acquire_hash_lock()` before dedupe-capable writes and `vdo_continue_hash_lock()` after write/compress/dedupe completions.
- Compression path: `vdo_share_compressed_write_lock()` lets a compressed write share the packed-block PBN lock with the hash lock.
- Device lifecycle: `dm-vdo-target.c` creates hash zones during decode/load, starts the index during load, resumes/drains zones during resume/suspend, and exposes index messages.
- Diagnostics: `dump.c` calls `vdo_dump_hash_zones()`; stats collection calls `vdo_get_dedupe_statistics()`.
- Index persistence: UDS advice is a 10-byte version/state/PBN encoding stored in `uds_record_data`.

## Risks

- State transitions rely on strict thread affinity. Calling a transition from the wrong zone can corrupt lock membership or PBN lock ownership.
- Timeout handling intentionally lets timed-out UDS requests complete later. Reusing a context before it reaches `TIMED_OUT_COMPLETE` would race with UDS callback ownership.
- Hash collision handling compares data and bypasses optimization; missing this guard would risk data corruption.
- Reference-count increment exhaustion triggers hash-lock rollover. Bugs in registration transfer or waiter movement could strand waiters or publish bad advice.
- Advice validation must reject unmapped, zero, or out-of-zone PBNs; stale advice is expected and handled, but misclassifying advice as verified is unsafe.
- `blocks_equal()` compares in `u64` chunks and assumes block alignment/size behavior compatible with VDO buffers.
- Administrative index open/close state is partially asynchronous and protected by a spinlock; incorrect target-state changes could leave dedupe disabled, offline, or stuck changing.

## Test/Build Signals

- Build must catch enum/name drift through `BUILD_BUG_ON()` in `get_hash_lock_state_name()`.
- Runtime assertions check hash-zone thread affinity, agent identity, reference counts, wait queues, duplicate lock ownership, and encoded advice size.
- Useful behavioral tests include concurrent identical writes, stale UDS advice, compressed duplicate writes, UDS timeouts, context exhaustion, index enable/disable/create/close messages, suspend/resume with pending UDS requests, and no-space paths that force agent selection or rollover.
- Stats signals include valid/stale advice counters, concurrent data matches/collisions, current dedupe queries, UDS timeout counts, and dedupe-context busy counts.
