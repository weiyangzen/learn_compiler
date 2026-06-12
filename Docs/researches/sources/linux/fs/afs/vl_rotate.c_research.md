# Research: sources/linux/fs/afs/vl_rotate.c

## Purpose
This file implements cursor-based selection and rotation across AFS volume-location servers. It starts a VL operation, refreshes DNS-derived VL server lists when needed, probes servers, chooses responsive servers by RTT, iterates server addresses, and converts per-call errors into a cumulative operation result.

## Important APIs/Data Structures
- `afs_begin_vlserver_operation(struct afs_vl_cursor *, struct afs_cell *, struct key *)` initializes a VL cursor.
- `afs_select_vlserver(struct afs_vl_cursor *)` advances the cursor to the next usable server address and returns whether the caller should issue another RPC.
- `struct afs_vl_cursor` carries the cell, key, server list, selected server/address, untried masks, retry flags, call result fields, and cumulative error.
- `struct afs_cell` supplies DNS status, lookup counters, and the RCU-protected `vl_servers` list.
- `struct afs_addr_list` provides `preferred`, `responded`, and `probe_failed` address state populated by probing.

## Control Flow
The operation begins with cursor zeroing, default cumulative error `-EDESTADDRREQ`, and a signal check. The first `afs_select_vlserver()` iteration calls `afs_start_vl_iteration()`, which queues a DNS lookup if records are unavailable or expired, waits for an initial lookup when necessary, handles not-found/unavailable states, and snapshots the current VL server list under `cell->vl_servers_lock`.

After the server list is loaded, `afs_select_vlserver()` sends probes and waits for responses. It first tries `server_list->preferred`; otherwise it scans untried servers for those marked responding and chooses the lowest probe RTT. It then takes a reference to the selected server's address list and iterates addresses that both responded and did not fail probing. Preferred address handling biases toward the address list's preferred slot but falls back to the first available response.

On later iterations, the cursor evaluates the previous call result. Success and local failures stop the operation. Connection-level failures rotate to another address on the same server. Unsupported operations or server-side weirdness move to the next server. `-ECONNRESET` sets a retry flag that can restart from a fresh server list once. Before leaving an address list, a responding nonpreferred address can become the new preferred address.

## Dependencies
The implementation depends on cell DNS state management (`afs_queue_cell()` and `AFS_CELL_FL_DO_LOOKUP`), VL probe helpers in `vl_probe.c`, server-list reference helpers, address-list reference helpers, rxrpc address formatting for tracing, Linux signal handling, wait-var primitives, RCU-protected list access, and AFS abort/error constants.

## Integration Points
VLDB lookup code in `volume.c` and other VL clients wraps RPC calls in `afs_begin_vlserver_operation()` / `afs_select_vlserver()` / `afs_end_vlserver_operation()`. Probe results from `vl_probe.c` determine the candidate server/address set. The selected `vc->server`, `vc->alist`, and `vc->addr_index` are consumed by `vlclient.c` request constructors when assigning `call->peer` and `call->service_id`.

## Risks
Cursor state spans multiple RPC attempts, so stale `alist`, `server_list`, or call result fields could cause leaks or incorrect retries. The bitmask representation limits the maximum server count to word size. DNS waiting is interruptible and must translate to restartable errors. Error prioritization directly affects mount/user errors and can hide later actionable errors if ordering is wrong. Preferred-address writes are intentionally opportunistic and depend on observed response state.

## Test/Build Signals
Build signals are normal AFS compilation with VL cursor declarations in internal headers. Runtime validation should cover expired DNS records, no DNS record, several responding VL servers, all unresponsive servers, address-level connection failures, unsupported-operation fallback, remote abort classification, and signal interruption during DNS or probe waiting. Trace/debug output from selection and probe paths helps confirm rotation order.
