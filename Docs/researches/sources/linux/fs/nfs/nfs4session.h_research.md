# Research: sources/linux/fs/nfs/nfs4session.h

## Purpose

`nfs4session.h` declares the NFSv4.1 session and slot-table interfaces shared between session management, state recovery, RPC sequence handling, callback handling, and tracing. It is active only when `CONFIG_NFS_V4` is enabled.

## Important APIs and Data Structures

- Slot constants define default forechannel size (`NFS4_DEF_SLOT_TABLE_SIZE`), default callback slot-table size (`NFS4_DEF_CB_SLOT_TABLE_SIZE`), absolute max table size (`NFS4_MAX_SLOT_TABLE`), max slot ID, and `NFS4_NO_SLOT`.
- `struct nfs4_slot` records the parent table, linked-list pointer, generation, slot number, current and acknowledged sequence numbers, highest sent sequence, and privileged/sequence-complete flags.
- `enum nfs4_slot_tbl_state` currently defines `NFS4_SLOT_TBL_DRAINING`.
- `struct nfs4_slot_table` contains the parent session, slot list, used-slot bitmap, spinlock, RPC wait queue, normal waitqueue, slot bounds, target/server high slot IDs, derivative fields for target filtering, generation, drain completion, and state bits.
- `struct nfs4_session` stores the session ID, flags, session state, crypto/SSV metadata, forechannel/backchannel attributes and slot tables, and owning `nfs_client`.
- `enum nfs4_session_state` exposes `NFS4_SESSION_INITING` and `NFS4_SESSION_ESTABLISHED`.
- Inline helpers include `nfs4_slot_tbl_draining()`, `nfs4_test_locked_slot()`, `nfs4_get_session()`, `nfs4_has_session()`, `nfs4_has_persistent_session()`, `nfs4_copy_sessionid()`, and `nfs_session_id_hash()`.

## Control Flow

The header does not implement long control flows, but it defines the contracts used by `nfs4session.c`. Callers set up tables, allocate or look up slots under `slot_tbl_lock`, wait for callback-observed seqids to complete, update target slot IDs from SEQUENCE replies, and tear down the tables during session destruction. Session lifecycle functions allocate, initialize, and destroy a client session after protocol negotiation.

## Dependencies

The header depends on NFSv4 protocol types such as `struct nfs4_sessionid`, `struct nfs4_channel_attrs`, `struct nfs4_sequence_res`, and `SESSION4_PERSIST`, plus kernel primitives including spinlocks, completions, wait queues, bitmaps, and CRC32 hashing. It is included by `nfs4session.c`, `nfs4state.c`, `nfs4trace.c`, and other NFSv4 session users.

## Integration Points

The slot-table declarations are the common ABI between RPC sequence allocation, callback sequence validation, state-manager draining, tracepoints, and pNFS data-server session setup. The persistent-session helper exposes negotiated session flags to higher-level recovery decisions. The hash macro gives tracepoints a compact printable session identifier without exposing the full session ID.

## Risks

- `SLOT_TABLE_SZ` is sized from `NFS4_MAX_SLOT_TABLE`; changing max slots requires checking bitmap users and trace formatting.
- Several helpers assume `clp->cl_session` remains valid while accessed; callers need appropriate client/session lifetime protection.
- Slot locking helpers operate on raw bitmap bits and rely on external locking discipline.
- The `nfs_session_id_hash()` macro hashes the session ID for observability, not identity; collisions are possible in traces.

## Test and Build Signals

Header correctness is primarily signaled by successful NFSv4 builds and consumers compiling with `CONFIG_NFS_V4`. Runtime coverage comes from NFSv4.1 mounts, SEQUENCE RPC execution, callback channel operation, session reset paths, and tracepoint formatting that uses slot/session fields.
