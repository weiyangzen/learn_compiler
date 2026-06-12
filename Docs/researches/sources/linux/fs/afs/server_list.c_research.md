# Research: sources/linux/fs/afs/server_list.c

## Purpose
`server_list.c` builds and maintains replaceable per-volume fileserver lists from VLDB records. It also attaches volume entries to each server's volume list so callback and volume-management code can find affected volumes.

## Important APIs/Data Structures
- `afs_alloc_server_list()` converts an `afs_vldb_entry` into an `afs_server_list`.
- `afs_put_serverlist()` drops server active-use references and frees the list by RCU.
- `afs_annotate_server_list()` compares old and new lists and carries change detection.
- `afs_attach_volume_to_servers()`, `afs_reattach_volume_to_servers()`, and `afs_detach_volume_from_servers()` maintain `server->volumes` links.

## Control Flow
Allocation counts usable VLDB sites for the requested volume type, detects RO replication state using `NEWREPSITE` and `DONTUSE`, allocates a flexible list, looks up each server record, marks excluded entries, and insertion-sorts by UUID while deduplicating. Attach inserts each server entry into the server's volume list ordered by volume ID. Reattach replaces matching entries in place, adds new ones, and removes old ones to avoid full list rebuilds.

## Dependencies
The file depends on VLDB server masks/flags, volume types, `afs_lookup_server()`, server lifetime helpers, RCU freeing, and the cell `vs_lock` protecting server volume lists.

## Integration Points
Volume creation/status-refresh code uses these routines when installing or replacing `volume->servers`. `rotate.c` consumes the resulting list and observes exclusion/busy/offline flags. Callback code can traverse `server->volumes` to invalidate affected volumes.

## Risks
RO replication cutover logic must avoid mixing old and new replica sites in a way that regresses visible data. The list is sorted by UUID, and alias detection relies on that ordering. Server active refs are held by list entries, so put/unuse pairing is essential. Reattach must preserve callback expiry data for unchanged server entries.

## Test/Build Signals
Runtime testing should cover VLDB records with RW/RO/BK masks, no usable servers returning `-EDESTADDRREQ`, duplicate UUIDs, DONTUSE/NEWREPSITE combinations, server lookup failures, and replacement list annotation. `/proc` server and volume views help confirm attachment state.
