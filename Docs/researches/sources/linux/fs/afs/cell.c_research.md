# Research: sources/linux/fs/afs/cell.c

## Purpose
Manages AFS cell records: lookup/create, root cell setup, DNS/VL server refresh, activation/deactivation, reference and active-use counting, garbage collection, proc registration, and purge on namespace teardown.

## Important APIs/data structures
- `afs_find_cell()` and `afs_lookup_cell()` find or create cells in `net->cells`.
- `afs_alloc_cell()` validates names, allocates cell/key names, initializes locks/trees/timers/work, and seeds VL server lists.
- `afs_cell_init()` sets the workstation/root cell.
- `afs_update_cell()` refreshes VL server lists through DNS and records lookup status/expiry.
- `afs_get_cell/put_cell`, `afs_use_cell/unuse_cell`, `afs_queue_cell`, and `afs_set_cell_timer` manage lifetime and activity.
- `afs_manage_cell()` transitions cells through setup, active, removing, and dead states.

## Control flow
Lookup first tries the rb-tree under read lock, otherwise allocates a candidate outside locks, inserts it under write lock if no duplicate appeared, optionally queues DNS lookup, and waits for active/dead state unless the lookup reason allows no wait. The manager work activates proc state, performs DNS lookup when requested, schedules expiry timers, and when inactive/expired removes the cell from rb-trees/proc, purges servers, drops root volume, marks dead, and performs final put. Purge clears the workstation cell, unpins no-GC cells, queues managers, and waits for outstanding cells to drain.

## Dependencies
Depends on DNS/address-list helpers, VL server list helpers, proc setup/removal, server purge, volume refcounting, rb-trees, RCU, workqueues, timers, wait variables, and memory-ordering primitives.

## Integration points
Cells anchor VL servers, file servers, volumes, dynamic root entries, callback volume lookup, and RxRPC security/server state. `addr_list.c` supplies configured/DNS VL addresses used here.

## Risks
Cell lifecycle has multiple counters (`ref`, `active`, `cells_outstanding`) plus RCU and workqueue/timer callbacks; leaks or premature free are high-impact. DNS failure status maps to different user-visible errors. Name validation lowercases and forbids several characters; rootcell parsing also rejects malformed dotted names. `afs_queue_cell()` does not take an explicit ref despite comments mentioning workqueue ownership, so lifetime assumptions depend on surrounding refs.

## Test/build signals
Tests should cover rootcell initialization, duplicate concurrent lookup, configured VL addresses, DNS success/not-found/temp failure, inactive GC, namespace purge, proc cell ordering, and wait behavior for active/dead transitions.
