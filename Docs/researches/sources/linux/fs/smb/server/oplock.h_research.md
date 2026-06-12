# Research: sources/linux/fs/smb/server/oplock.h

## Purpose
Declares the ksmbd oplock, lease, durable-handle, and create-context interfaces shared between SMB2 create, file, connection, and break-ack handling code.

## Important APIs/Data Structures
- State constants: `OPLOCK_WAIT_TIME`, `OPLOCK_STATE_NONE`, `OPLOCK_ACK_WAIT`, `OPLOCK_CLOSING`, and break transition flags.
- `struct lease_ctx_info`: parsed lease request context, including key, requested state, flags, duration, parent key, epoch, version, and directory marker.
- `struct lease_table` and `struct lease`: per-client lease registry and per-open lease state.
- `struct oplock_info`: per-file oplock/lease state with connection/session/work/file pointers, level, state, pending break bit, fid, refcount, wait queues, and list nodes.
- Break payload structs: `lease_break_info` and `oplock_break_info`.
- Public APIs for granting, breaking, closing, mapping leases, parsing contexts, creating response contexts, lease lookup, durable reconnect validation, and parent lease breaks.

## Control Flow
The header has no runtime flow. It exposes the operations used by SMB2 open, write/truncate, close, break acknowledgement, durable reconnect, and connection teardown paths.

## Dependencies
- `smb_common.h` supplies SMB2 lease key sizes, GUID sizes, constants, and protocol types.
- Forward-used ksmbd types include work, connection, file, inode, session, share config, and user structures.
- Implementations rely on kernel lists, atomics, wait queues, and RCU through the structure fields.

## Integration Points
- `oplock.c` implements the declared APIs.
- SMB2 create/open code uses lease parsing and response context builders.
- SMB2 oplock break command handlers use lookup and transition functions.
- Server connection teardown uses `destroy_lease_table`.
- Durable-handle paths use `smb2_check_durable_oplock`.

## Risks
- Public structure fields expose synchronization-sensitive internals to multiple compilation units.
- Constants define protocol state transitions; misuse can grant stronger caching than allowed.
- Lease version differences are encoded in shared structs, so callers must pass version-correct contexts.

## Test/Build Signals
- Build catches prototype and structure-field drift.
- Oplock/lease interop tests validate that callers and implementation agree on state constants and response formats.
- Race testing is needed anywhere external code manipulates `struct oplock_info` references.
