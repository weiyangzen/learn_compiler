# Research: sources/linux/fs/smb/server/mgmt/user_session.c

## Purpose
`user_session.c` manages authenticated SMB sessions, multichannel bindings, tree connection collections, RPC pipe handles, preauthentication session records, global session lookup, procfs session reporting, reconnect/expiration handling, and session destruction.

## Important APIs/Data Structures
Key globals are `session_ida`, `sessions_table`, and `sessions_table_lock`. Public APIs include session creation/destruction, registration/deregistration, local and global lookup, refcount get/put, previous-session destruction, preauth session allocation/lookup, tree ID allocation/release, RPC open/close/method lookup, and procfs sessions creation. Local `struct ksmbd_session_rpc` tracks userspace RPC pipe IDs and methods.

## Control Flow
Session creation allocates a session, initializes file table, xarrays, locks, refcount, state, ID, hash-table entry, procfs entry, and stats. Registration stores the session in the connection xarray and expires stale sessions. Lookups take references and update activity timestamps. Deregistration removes channels and destroys sessions when no channels remain. Destruction logs off tree connects, destroys files, frees users, closes RPC handles, frees channels, releases IDs, and frees the session. RPC open maps a pipe name to a method, allocates an IPC ID, stores it, asks userspace to open, and cleans up on failure.

## Dependencies
It depends on IDA, xarray, hash tables, rwsems, procfs, connection management, IPC transport, user config, tree/share management, VFS file table helpers, misc/proc helpers, and stats counters.

## Integration Points
SMB2 session setup creates/registers sessions and stores authenticated users. SMB commands look up sessions by ID through the connection or global table for binding. Tree connect state is owned under each session. Named pipe RPC code uses the RPC handle list. Authentication uses preauth sessions for SMB 3.1.1 binding key derivation.

## Risks
Session lifetime is concurrency-sensitive: sessions are reachable from per-connection xarrays, the global hash, channel lists, procfs readers, and request workers. Lock ordering between `sessions_table_lock`, `conn->session_lock`, and session locks must remain consistent. Refcount initial value and get/put paths must account for table ownership and active requests. RPC open currently returns `-EINVAL` for several allocation/open failures, losing exact errno information.

## Test/Build Signals
Runtime signals include session setup/logoff, reconnect with durable file cleanup, multichannel binding and deregistration, session expiration, procfs session listing, RPC pipe open/read/write/close flows, preauth session lookup for SMB 3.1.1, and stress tests with disconnects during active requests.
