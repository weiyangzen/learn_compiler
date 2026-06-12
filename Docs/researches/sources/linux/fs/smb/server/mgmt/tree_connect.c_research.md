# Research: sources/linux/fs/smb/server/mgmt/tree_connect.c

## Purpose
`tree_connect.c` manages SMB tree connections, which bind an authenticated session to a named share. It coordinates share lookup, userspace authorization, tree ID allocation, xarray registration, reference counting, disconnect notification, and session-logoff cleanup.

## Important APIs/Data Structures
Public functions include `ksmbd_tree_conn_connect()`, `ksmbd_tree_connect_put()`, `ksmbd_tree_conn_disconnect()`, `ksmbd_tree_conn_lookup()`, and `ksmbd_tree_conn_session_logoff()`. It uses `struct ksmbd_tree_connect`, `struct ksmbd_tree_conn_status`, session tree connection xarrays, and userspace `ksmbd_tree_connect_response`.

## Control Flow
Connect starts by fetching share config, allocating a tree connection, acquiring a TID, and asking userspace whether the session may connect. A successful response fills flags, optionally refreshes stale share config, links the user and share, initializes refcount/state, stores the tree in the session xarray, and increments stats. Disconnect erases the xarray entry, notifies userspace, releases the TID, decrements stats, and drops the final reference. Lookup returns only connected trees with a live refcount.

## Dependencies
It depends on IPC transport, connection peer address helpers, session/user/share management, xarray, and stats counters.

## Integration Points
SMB2 TREE_CONNECT handlers call connect and later mark the state connected. Command handlers look up TIDs through `ksmbd_tree_conn_lookup()`. Session logoff calls `ksmbd_tree_conn_session_logoff()` to disconnect all shares.

## Risks
The returned status mixes KSMBD userspace tree status values and negative kernel errors, so callers must interpret carefully. State transitions must prevent lookups from using `TREE_NEW` or `TREE_DISCONNECTED` entries. Refcount and xarray removal ordering protects shares and tree structs from premature free.

## Test/Build Signals
Runtime signals include successful tree connect, missing share, invalid user/host denied, stale share update, repeated disconnect, logoff with multiple tree connections, and TID reuse after release.
