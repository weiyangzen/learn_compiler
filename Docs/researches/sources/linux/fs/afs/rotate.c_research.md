# Research: sources/linux/fs/afs/rotate.c

## Purpose
`rotate.c` implements fileserver and endpoint selection for AFS file operations. It rotates across replicas and addresses, reacts to remote aborts, updates volume/server state, waits for probes, and decides whether to retry, fail over, sleep, restart with fresh topology, or stop.

## Important APIs/Data Structures
- `afs_select_fileserver(struct afs_operation *op)` is the main rotation state machine.
- `afs_clear_server_states()` releases per-operation endpoint-state references.
- `struct afs_server_state` stores probe sequence, untried address mask, wait entry, and pinned endpoint state for each server.
- `afs_dump_edestaddrreq()` prints diagnostic state when no destination address can be selected.

## Control Flow
The first call checks volume status, snapshots the current server list, captures endpoint probe state for each server, and seeds the untried-server mask. Later calls evaluate the previous call result. Success updates volume state and stops; local failures usually stop; aborts branch by code. `VNOVOL` and `VMOVED` trigger volume status refresh and possible restart. `VOFFLINE`, `VBUSY`, and related codes mark server-entry state and may sleep/retry. Network reachability errors rotate addresses, then servers. Server selection waits for probe results, picks an untried responding server with the highest preferred endpoint priority, updates server records if needed, and chooses a responsive address.

## Dependencies
This file depends on fileserver probe APIs, volume status refresh, server record update, address preferences, RxRPC peer metadata, AFS/VL abort constants, UAE constants, timers/sleeps, and signals for interruptible operations.

## Integration Points
`fs_operation.c` calls `afs_select_fileserver()` around issuing AFS/YFS RPCs. `validation.c` uses `afs_update_volume_state()` called from here after successful replies. `server.c` supplies `afs_check_server_record()`. `fs_probe.c` supplies wait/probe helpers. `misc.c` supplies error accumulation.

## Risks
The retry state machine is the main correctness risk: wrong handling of `VMOVED`, `VNOVOL`, busy/offline volumes, or RO replication can cause stale reads, unnecessary failure, or endless retry. Address masks use bit operations sized by `unsigned long`, so server/address counts must stay within configured limits. Interruptibility must be honored to avoid stuck tasks.

## Test/Build Signals
Runtime signals include tracepoints from `trace_afs_rotate`, notice logs for busy/offline volumes, and diagnostic output for `EDESTADDRREQ` with `CONFIG_AFS_DEBUG_CURSOR`. Test scenarios should cover multi-address failover, multi-replica RO volumes, VNOVOL/VLDB refresh, VMOVED, busy sleep/retry, unsupported-operation downgrade, and interrupted waits.
