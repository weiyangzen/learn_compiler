# Research: sources/linux/fs/nfs/nfs40proc.c

## Purpose
`nfs40proc.c` defines NFSv4.0 minor-version procedure support and recovery operations. It adapts generic NFSv4 state management to v4.0 semantics for sequence slots, renewals, migration recovery, expired opens, and lock-owner release.

## Important APIs/Data Structures
- `nfs_v4_0_minor_ops` is the exported v4.0 minor-version operations table.
- `nfs40_call_sync_ops` prepares/completes v4.0 sequence state around synchronous compounds.
- `nfs40_sequence_slot_ops` processes and frees v4.0 slots.
- `nfs40_reboot_recovery_ops` and `nfs40_nograce_recovery_ops` define state recovery callbacks.
- `nfs40_state_renewal_ops` provides async/sync RENEW behavior.
- `nfs40_mig_recovery_ops` provides FS_LOCATIONS and FSID_PRESENT migration checks.
- `struct nfs_release_lockowner_data` carries async RELEASE_LOCKOWNER state.

## Control Flow
Synchronous v4.0 calls set up sequence state before RPC and free/complete slots afterward. Async renewal allocates `nfs4_renewdata`, sends RENEW, renews lease on success, and schedules lease/path recovery on errors. Migration helpers append RENEW to FS_LOCATIONS or FSID_PRESENT compounds and update leases. RELEASE_LOCKOWNER prepares a sequence, sends the async RPC, renews lease or schedules recovery based on status, and frees lock state on release.

## Dependencies
The file depends on generic NFSv4 procedure tables, state/delegation/slot/session helpers, RPC task callbacks, NFSv4 tracepoints, and v4.0 client functions from `nfs40.h`.

## Integration Points
Generic NFSv4 code selects `nfs_v4_0_minor_ops` for minor version 0. `nfs40client.c` supplies init/shutdown and trunking discovery callbacks referenced by the table. NFSv4 state manager code uses the recovery and renewal operation sets.

## Risks
NFSv4.0 lacks newer session semantics, so slot release and lease renewal must be exact. Expired open handling clears delegation state because v4.0 cannot recover delegations the same way. Async release paths must retain/free lock state exactly once. Error handling differentiates lease moved, stale client IDs, delays, and callback path failures.

## Test/Build Signals
Runtime signals include v4.0 RENEW success/failure, lease-moved migration recovery, FS_LOCATIONS/FSID_PRESENT compounds, reboot and no-grace state recovery, expired opens with delegation clearing, RELEASE_LOCKOWNER RPCs, and no leaked sequence slots under synchronous calls.
