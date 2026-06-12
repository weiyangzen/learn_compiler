# Research: sources/linux/fs/afs/fs_probe.c

## Purpose
`fs_probe.c` probes AFS fileserver endpoints to discover responsive addresses, round-trip time, YFS capability, and 64-bit file support. It keeps probe state fresh with fast/slow polling lists and supplies operation code with endpoint responsiveness information.

## Important APIs and data structures
- `struct afs_endpoint_state` records address list, responsive/failed sets, error state, RTT, and probe sequence.
- `afs_fs_probe_fileserver()` starts asynchronous `FS.GetCapabilities` probes to all server addresses.
- `afs_fileserver_probe_result()` processes each probe result and updates server/endpoint flags.
- `afs_wait_for_fs_probes()` waits until an operation has a responsive untried address or probes finish.
- `afs_fs_probe_dispatcher()`, `afs_fs_probe_timer()`, and `afs_probe_fileserver()` drive periodic or immediate probing.
- `afs_wait_for_one_fs_probe()` waits briefly for one server's probe to produce a usable endpoint.

## Control flow
Probe setup allocates a new endpoint state, inherits prior responsive addresses, installs a new address list under the server fs lock, supersedes the old state, updates address preferences, and sends asynchronous GetCapabilities calls in priority order. Each result records per-address errors, marks responsive or failed bits, detects YFS service replies, updates server flags, records srtt, and completes the probe set when all addresses finish.

Completed probe sets move the server to a slow poll list when any address responded or a fast poll list otherwise. The dispatcher takes due servers from fast/slow lists, probes them, requeues itself if needed, or arms the timer for the next due poll. Wait helpers monitor probe waitqueues and superseded endpoint states.

## Dependencies
This file depends on `afs_fs.h`, `internal.h`, `protocol_afs.h`, and `protocol_yfs.h`. It calls `afs_fs_get_capabilities()` from `fsclient.c`, rxrpc srtt helpers, address preference logic, server/address reference helpers, timers, workqueues, seqlocks, RCU, and waitqueues.

## Integration points
Server rotation uses endpoint states to choose usable addresses and may wait through `afs_wait_for_fs_probes()`. `fsclient.c` delivers GetCapabilities completion into `afs_fileserver_probe_result()`. Periodic probing keeps NAT mappings alive and keeps server capability flags current for `FS.FetchData64`, `FS.StoreData64`, and YFS/AFS dispatch decisions.

## Risks
Probe state is RCU-managed and can be superseded while operations are waiting, so waiters must detect `AFS_ESTATE_SUPERSEDED`. `afs_wait_for_fs_probes()` initializes `still_probing` to true, so its first no-probe fast path depends on subsequent checks. Address bitsets assume the number of addresses fits in an unsigned long. Local ENOMEM during probe allocation is recorded as local failure and can bias operation failover.

## Test/build signals
Build signals include GetCapabilities done/destructor hooks linking to this file. Runtime signals include server flags `AFS_SERVER_FL_RESPONDING`, `AFS_SERVER_FL_IS_YFS`, and `AFS_SERVER_FL_HAS_FS64` changing after probes, fast polling for nonresponsive servers, slow polling for responsive ones, preferred address changes to lower RTT endpoints, and waiters waking on probe completion.
