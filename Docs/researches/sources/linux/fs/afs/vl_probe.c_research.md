# Research: sources/linux/fs/afs/vl_probe.c

## Purpose
This file probes AFS volume-location servers before VLDB operations use them. It sends asynchronous `VL.GetCapabilities` calls to every known address of each unprobed VL server, records which endpoints responded, measures route RTT through rxrpc peer state, and wakes VL rotation code once at least one usable server is available.

## Important APIs/Data Structures
- `afs_send_vl_probes(struct afs_net *, struct key *, struct afs_vlserver_list *)` starts probing all unprobed VL servers in a list.
- `afs_wait_for_vl_probes(struct afs_vlserver_list *, unsigned long untried)` waits until an untried server responds or probing drains.
- `afs_vlserver_probe_result(struct afs_call *)` is the completion callback for capability probes.
- `struct afs_vlserver` owns `probe`, `probe_outstanding`, `probe_lock`, `probe_wq`, `rtt`, and flag bits such as `AFS_VLSERVER_FL_PROBING`, `AFS_VLSERVER_FL_PROBED`, `AFS_VLSERVER_FL_RESPONDING`, and `AFS_VLSERVER_FL_IS_YFS`.
- `struct afs_addr_list` tracks per-address `responded`, `probe_failed`, `preferred`, `addrs[]`, and address priority.

## Control Flow
`afs_send_vl_probes()` scans the VL server list and skips servers already marked probed. For each remaining server, it atomically sets the probing bit and calls `afs_do_probe_vlserver()`. That helper takes an address-list reference under `server->lock`, resets probe state, initializes the outstanding count, and launches one capability RPC per address in descending address priority. RPC allocation failures are folded into the cumulative error and immediately decrement outstanding probes.

When a probe RPC completes, `afs_vlserver_probe_result()` classifies the result. Successful calls and remote aborts count as responses; local key/network allocation failures are marked as local failures; connection failures set per-address failure bits. Responding endpoints update service identity, YFS capability flags, server RTT, address-list preferred index, and server responsiveness bits under `probe_lock`. `afs_done_one_vl_probe()` decrements the outstanding count and, when it reaches zero, clears probing state and wakes waiters.

`afs_wait_for_vl_probes()` filters the caller's untried bitmask to servers still probing, returns immediately if any already responded, otherwise installs wait-queue entries on each server's `probe_wq` and sleeps interruptibly until a response, all probes end, or a signal arrives. On exit it chooses the responding untried server with the lowest recorded RTT and stores it in `vllist->preferred`.

## Dependencies
The file depends on AFS internal types from `internal.h`, VL RPC stubs from `vlclient.c` through `afs_vl_get_capabilities()`, protocol constants from `protocol_yfs.h`, rxrpc helpers such as `rxrpc_kernel_get_srtt()` and `rxrpc_kernel_remote_addr()`, Linux wait queues, atomics, bit operations, and tracepoints for VL probe and IO errors.

## Integration Points
VL server rotation in `vl_rotate.c` calls `afs_send_vl_probes()` and `afs_wait_for_vl_probes()` before selecting a server/address. The capability probe RPC type in `vlclient.c` routes both `.done` and `.immediate_cancel` to `afs_vlserver_probe_result()`. Address-list preference updates feed later VL and file-server endpoint selection. Service ID/YFS detection controls whether later clients talk AFS VL or YFS VL.

## Risks
The code relies on bitmask sizing with `1UL << nr_addrs` and `1UL << nr_servers`, so callers must keep counts within native word capacity. Probe completion is highly concurrent: RTT, service identity, response flags, and wakeups must remain ordered so rotation sees coherent state. Error prioritization affects user-visible mount failures when no server responds. Interruptible waits may return restart errors only after no preferred responder was found.

## Test/Build Signals
Build coverage comes from `CONFIG_AFS_FS` compiling the AFS VL client/probe path. Runtime signals include `trace_afs_vl_probe`, `trace_afs_io_error`, `_debug()` logging, successful AFS cell volume lookup, and correct fallback when some VL endpoints time out. Tests should exercise multiple addresses, mixed YFS/non-YFS responses, failed call allocation, signal interruption, and all-probes-failed behavior.
