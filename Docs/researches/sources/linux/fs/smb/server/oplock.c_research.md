# Research: sources/linux/fs/smb/server/oplock.c

## Purpose
Implements ksmbd oplock and SMB2 lease management: allocation, reference counting, grant decisions, break notification, lease tables, create-context parsing/response construction, parent lease breaks, and durable-handle reconnect validation.

## Important APIs/Data Structures
- `struct oplock_info`: per-open oplock/lease object linking connection, session, file, level, break state, wait queues, lease entry, and refcount.
- `struct lease`, `struct lease_ctx_info`, `struct lease_table`, `struct lease_break_info`, and `struct oplock_break_info`.
- Global lease registry: `lease_table_list` protected by `lease_list_lock`, with per-client lease tables.
- Public state transitions: `opinfo_write_to_read`, `opinfo_read_handle_to_read`, `opinfo_write_to_none`, `opinfo_read_to_none`, and `lease_read_to_write`.
- Grant/break APIs: `smb_grant_oplock`, `smb_break_all_levII_oplock`, `smb_break_all_oplock`, `close_id_del_oplock`, `lookup_lease_in_table`, and `destroy_lease_table`.
- Create-context helpers: `parse_lease_state`, `smb2_find_context_vals`, `create_lease_buf`, durable response builders, maximal access, disk id, and POSIX response builders.

## Control Flow
On open, `smb_grant_oplock` allocates `oplock_info`, optionally allocates lease state, checks existing oplocks on the inode, upgrades same-client leases when possible, breaks conflicting exclusive/batch oplocks, then publishes the object through the inode list, global lease list, and `fp->f_opinfo`. Break paths call `oplock_break`, compute the target lease/oplock state, optionally send an interim pending response, enqueue or directly send break notifications, wait for acknowledgements or timeout, and wake waiters. Close paths remove the oplock from inode and lease lists, clear `fp->f_opinfo`, wake break waiters, decrement counters, and release references.

## Dependencies
- `glob.h`, `oplock.h`, `smb_common.h`, SMB2 status constants, `connection.h`, session, share config, and tree-connect headers.
- Global file lookup, work allocation/queueing, response pinning, connection writes, inode/file cache, VFS durable-owner/name validation, id-to-SID conversion, and SMB2 PDU structures.
- Kernel RCU, rwlocks, spinlocks, wait queues, atomics, and list primitives.

## Integration Points
- SMB2 create/open calls use `parse_lease_state`, `smb_grant_oplock`, and create-context response builders.
- Write, truncate, close, and conflicting open paths call break helpers to preserve cache coherency.
- SMB2 oplock/lease break ACK handling uses lookup and state transition APIs declared in `oplock.h`.
- Durable handle reconnect uses `smb2_check_durable_oplock` to validate owner, client GUID, lease key, handle caching, version, and name.
- Connection teardown calls `destroy_lease_table`.

## Risks
- Concurrency is high-risk: `oplock_info` is visible through RCU, inode lists, global lease lists, and file pointers with separate locks/refcounts.
- Break notification waits can time out and force state to none; client behavior and delayed ACKs affect cache semantics.
- Lease key uniqueness is global per client GUID; mistakes in `find_same_lease_key` can alias leases across files.
- Create-context parsing accepts untrusted offsets/lengths and relies on prior SMB2 message validation.
- Response builders encode protocol-visible structures by hand; size, offset, or tag mistakes break client interop.

## Test/Build Signals
- Kernel build catches structure/API drift across SMB2 PDU, file-cache, connection, and VFS code.
- SMB client interop tests should cover exclusive, batch, level II, read/write/handle leases, parent leases, concurrent opens, truncation, writes, closes, and durable reconnect.
- Stress tests with concurrent opens/closes and disconnects are needed for RCU/refcount/list correctness.
- Protocol tests should inspect lease and durable create contexts, break notifications, ACK behavior, and timeout fallback.
