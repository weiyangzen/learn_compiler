# Research: sources/linux/fs/smb/server/connection.h

## Purpose
This header defines the ksmbd connection and transport contracts. It provides the connection state machine, per-connection data layout, transport operation vectors, global connection table declarations, and inline state accessors/mutators.

## Important APIs/Data Structures
`struct ksmbd_conn` carries negotiated SMB version ops/values, status, capabilities, peer address, request buffer, transport pointer, NLS/Unicode state, session xarray, request counters, credits, request lists, stats, NTLMSSP state, preauth data, auth mechanism choices, async IDA, cipher/signing/compression state, multi-channel flags, and refcounted release work. `struct ksmbd_transport_ops` abstracts disconnect, shutdown, read, writev, RDMA read/write, and free operations. `struct ksmbd_conn_ops` provides server process/terminate callbacks.

## Control Flow
The inline functions read or write the connection status using `READ_ONCE()` and `WRITE_ONCE()`, implementing states such as new, good, exiting, need negotiate, need setup, need reconnect, and releasing. Other declared functions implement allocation, free, refcounting, request queues, write/RDMA operations, handler loop, and transport lifecycle.

## Dependencies
The header depends on kernel networking, kthread, NLS, Unicode, workqueue, list, and SMB common/work headers. It conditionally stores IPv6 peer bytes depending on `CONFIG_IPV6`.

## Integration Points
Every transport and request handler uses this type. Session management stores sessions in `conn->sessions`; auth stores NTLM/SPNEGO/preauth fields; work processing uses request queues; RDMA/TCP implementations satisfy the transport ops.

## Risks
`struct ksmbd_conn` is shared across many subsystems, so lifetime and locking discipline are critical. The comment notes status placement is a temporary multi-session workaround. Transport ops must match connection lifecycle expectations, especially around shutdown and sleeping free paths.

## Test/Build Signals
Build signals are all server components agreeing on this shared structure. Runtime signals include valid state transitions during negotiate/session setup/logoff/reconnect, correct TCP/RDMA write behavior, and no use-after-free under async request and oplock lifetimes.
