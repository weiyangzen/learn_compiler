# Research: sources/linux/fs/smb/server/mgmt/ksmbd_ida.c

## Purpose
`ksmbd_ida.c` wraps Linux IDA allocation for KSMBD protocol identifiers. It centralizes SMB2 tree ID, session/user ID, async message ID, and generic ID allocation rules.

## Important APIs/Data Structures
The public functions are `ksmbd_acquire_smb2_tid()`, `ksmbd_acquire_smb2_uid()`, `ksmbd_acquire_async_msg_id()`, `ksmbd_acquire_id()`, and `ksmbd_release_id()`. All operate on a caller-owned `struct ida`.

## Control Flow
Callers pass the IDA associated with a session, connection, or global namespace. TID allocation uses `ida_alloc_range()` from 1 through `0xFFFFFFFE`. UID allocation uses `ida_alloc_min()` from 1 and retries if the reserved `0xFFFE` value is returned. Release returns an ID to the same IDA.

## Dependencies
The file depends on Linux IDA APIs and `KSMBD_DEFAULT_GFP` from `glob.h`.

## Integration Points
Session management uses these helpers for session IDs and tree connect IDs. Work cleanup releases async IDs through `ksmbd_release_id()`. Tree connect and user session code depend on the SMB2-specific reserved-value behavior.

## Risks
Callers must release IDs to the same IDA they were acquired from. `ksmbd_acquire_smb2_uid()` skips only one reserved value by retrying; future reserved ranges would need explicit handling. Returning negative errors must be propagated rather than cast to unsigned protocol IDs.

## Test/Build Signals
Build coverage comes from management and work code linking the helper functions. Runtime signals include session creation, tree connect creation, async request allocation, ID exhaustion tests, and disconnect/logoff cleanup returning IDs.
