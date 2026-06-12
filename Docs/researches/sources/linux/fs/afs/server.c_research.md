# Research: sources/linux/fs/afs/server.c

## Purpose
`server.c` manages live AFS fileserver records. It looks up or creates servers by UUID, binds RxRPC peers to servers, obtains address lists from VL servers, dispatches probes, reference-counts active use, expires unused records, and updates server address data when VLDB versions change.

## Important APIs/Data Structures
- `afs_find_server()` maps an RxRPC peer back to an active `afs_server` for incoming callbacks.
- `afs_lookup_server()` finds or creates a server record and probes it.
- `afs_get_server()`, `afs_use_server()`, `afs_unuse_server()`, `afs_unuse_server_notime()`, and `afs_put_server()` implement ref/active lifetime management.
- `afs_purge_servers()` and `afs_wait_for_servers()` support namespace/cell teardown.
- `afs_check_server_record()` refreshes address lists when marked stale.

## Control Flow
Lookup first tries the cell's UUID rbtree under a read lock. If absent, it allocates a candidate, installs it under a write lock, marks one creator, fetches addresses via VL-server rotation, and probes the fileserver. Other waiters block on the creating bit and observe either a created record or stored creation error. Active references delete expiry timers; dropping the last active reference starts a GC timer or queues destruction. Destruction removes the server from cell/proc/probe lists, gives up callbacks if needed, unbinds peer appdata, and releases final references through RCU.

## Dependencies
The file depends on cell server trees, VL-server operations, fileserver probing, RxRPC peer appdata, timers/workqueues, RCU, callback give-up RPCs, and server flags defined in `internal.h`.

## Integration Points
`server_list.c` calls `afs_lookup_server()` when building volume server lists. `rxrpc.c` calls `afs_find_server()` for incoming callbacks. `rotate.c` calls `afs_check_server_record()` before using a server. `main.c` and cell teardown call purge/wait routines.

## Risks
Concurrent server creation uses flags, barriers, and wait bits; mistakes can expose half-created records or lose creation errors. Expiry logic must not remove active servers or leak callbacks. Address-list updates must preserve a usable old list on interrupt when operations are uninterruptible. The peer appdata binding must be cleared before final removal to avoid callbacks referencing freed records.

## Test/Build Signals
Runtime signals include `/proc/net/afs/servers`, fileserver probe traces, server ref/active tracepoints, clean `servers_outstanding` drain on namespace exit, and callback give-up behavior on server expiry. Tests should cover duplicate UUID lookup, creation failure, VL address-version refresh, idle GC, and incoming callbacks after server lookup.
