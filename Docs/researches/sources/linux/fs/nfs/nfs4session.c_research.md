# Research: sources/linux/fs/nfs/nfs4session.c

## Purpose

`nfs4session.c` implements NFSv4.1 session slot-table management. It allocates, locks, frees, drains, resizes, and wakes slots for forechannel and backchannel SEQUENCE processing, and it owns session object allocation/destruction plus readiness checks for normal and data-server clients.

## Important APIs and Data Structures

- `struct nfs4_slot_table` is initialized with a linked list of `struct nfs4_slot`, a `used_slots` bitmap, a spinlock, an RPC priority wait queue, a slot completion waitqueue, dynamic slot limits, generation counters, and drain state.
- `struct nfs4_slot` stores slot number, current sequence number, last acknowledged sequence, highest sent sequence, generation, and flags.
- Slot lifecycle APIs include `nfs4_setup_slot_table()`, `nfs4_shutdown_slot_table()`, `nfs4_alloc_slot()`, `nfs4_lookup_slot()`, `nfs4_try_to_lock_slot()`, `nfs4_free_slot()`, and `nfs4_slot_wait_on_seqid()`.
- Wake/assignment APIs are `nfs41_wake_and_assign_slot()` and `nfs41_wake_slot_table()`.
- Dynamic sizing APIs are `nfs41_set_target_slotid()` and `nfs41_update_target_slotid()`.
- Session APIs are `nfs4_setup_session_slot_tables()`, `nfs4_alloc_session()`, `nfs4_destroy_session()`, `nfs4_init_session()`, and exported `nfs4_init_ds_session()`.

## Control Flow

Initialization starts with `nfs4_init_slot_table()`, which clears high-water slot state, initializes locking and wait queues, and creates a completion. `nfs4_realloc_slot_table()` grows the linked slot list as needed, then resets sequence numbers and slot limits under `slot_tbl_lock`. Shutdown frees the linked slots and destroys the RPC wait queue.

Slot allocation is bitmap-driven. `nfs4_alloc_slot()` finds the first zero bit up to `max_slotid`, lazily creates the linked-list slot object, marks it used, and updates `highest_used_slotid`. `nfs4_free_slot()` clears the bit and, if the freed slot was the high-water mark, scans downward to update `highest_used_slotid`; if no slots remain, it completes a drain. Callback code can wait for a specific `(slotid, seqid)` pair to leave flight via `nfs4_slot_wait_on_seqid()`.

RPC waiters are woken by assigning a slot into `nfs4_sequence_args` and `nfs4_sequence_res` in `nfs41_assign_slot()`. Non-privileged RPCs are not assigned slots while the table is draining. `nfs41_wake_slot_table()` repeatedly allocates slots and wakes waiters until no waiters can be assigned.

Dynamic slot-table resizing consumes the server's `sr_highest_slotid` and `sr_target_highest_slotid` from SEQUENCE replies. It clamps values to `NFS4_MAX_SLOTID`, filters apparent outliers using first and second derivative tracking, shrinks retired slots only when no higher slot is in use, and wakes waiters when the effective `max_slotid` grows.

Session setup allocates forechannel and, when negotiated, backchannel slot tables. Destruction sends `DESTROY_SESSION`, destroys the backchannel transport, releases slot tables, and frees the session.

## Dependencies

The file depends on SUNRPC task scheduling and wait queues, `bc_xprt` backchannel teardown, NFSv4 protocol structures, `nfs4_proc_destroy_session()`, `nfs4_client_recover_expired_lease()`, `nfs4_get_clid_cred()`, and data-server role helpers. It uses shared declarations from `nfs4session.h`.

## Integration Points

RPC sequence setup code consumes slots allocated here. The state manager in `nfs4state.c` drains slot tables during lease recovery, session reset, migration, and bind-connection operations. `nfs4trace.h` logs slot and session IDs through `nfs_session_id_hash()`. pNFS data server clients call the exported `nfs4_init_ds_session()` and use the MDS lease time as their DS lease.

## Risks

- Many functions require `slot_tbl_lock` but do not enforce it at runtime; misuse can corrupt the bitmap/list pairing.
- Linked-list slot allocation is lazy and order-dependent; shrink logic assumes slot numbers are contiguous from zero through `max_slots - 1`.
- Drain completion depends on `highest_used_slotid` being maintained correctly. A missed `nfs4_free_slot()` can stall recovery.
- Dynamic slot resizing filters outliers heuristically; overly aggressive filtering could delay using server-advertised capacity, while under-filtering could churn slot limits.
- `nfs4_destroy_session()` gets credentials and sends protocol teardown while the session object is still live; callers must not race destruction with active users.

## Test and Build Signals

Build requires NFSv4 session support under `CONFIG_NFS_V4`. Runtime signals include successful `EXCHANGE_ID`/`CREATE_SESSION`, stable SEQUENCE slot/seqid trace output, callback channel operation, no hung drain completions during server reboot or session reset, and successful pNFS DS session initialization. Stress tests should cover concurrent RPC slot exhaustion, server-driven slot shrink/grow, backchannel callbacks, and unmount/session destruction.
