# Research: sources/linux/fs/nfs/nfs4renewd.c

## Purpose

`nfs4renewd.c` implements the NFSv4 client lease renewal worker. It keeps server-side NFSv4 state alive by periodically scheduling asynchronous RENEW-style maintenance through the minor-version operation table on each `struct nfs_client`.

The file also owns the local lease-period update helper, including a hard maximum lease period and RPC reconnect timeout tuning derived from that lease.

## Important APIs and Data Structures

- `nfs4_renew_state(struct work_struct *work)` is the delayed-work callback stored in `nfs_client::cl_renewd`. It decides whether lease renewal, delegation callback validation, or delegation expiry is needed.
- `nfs4_schedule_state_renewal(struct nfs_client *clp)` computes the next renewal deadline and queues `cl_renewd` on `system_percpu_wq`.
- `nfs4_kill_renewd(struct nfs_client *clp)` synchronously cancels delayed renewal work.
- `nfs4_set_lease_period(struct nfs_client *clp, u32 period)` converts the server lease time from seconds to jiffies, caps it at `MAX_LEASE_PERIOD`, updates `cl_lease_time`, and sets RPC reconnect timeout limits.
- `struct nfs_client` fields used here include `cl_renewd`, `cl_res_state`, `cl_state`, `cl_lease_time`, `cl_last_renewal`, `cl_mvops`, `cl_lock`, and `cl_rpcclient`.
- `struct nfs4_state_maintenance_ops` supplies `get_state_renewal_cred()` and `sched_state_renewal()` so v4.0 and v4.1+ can renew through their own protocol mechanisms.

## Control Flow

`nfs4_renew_state()` derives `clp` from `cl_renewd.work`, exits early if `NFS_CS_STOP_RENEW` is set, then checks whether more than one third of the lease has elapsed since `cl_last_renewal`. If so it sets `NFS4_RENEW_TIMEOUT`; if delegations are present it also sets `NFS4_RENEW_DELEGATION_CB`.

When renewal is needed, it obtains a renewal credential through `state_renewal_ops`. Without a credential, the worker either marks the lease expired or expires all delegations if the only reason for renewal was delegation callback maintenance. With a credential, it queues asynchronous state renewal and tolerates transient `-EAGAIN` and `-ENOMEM`; other return values fall through to unreferenced delegation expiry without immediately requeueing. If no renewal is needed, it logs and schedules the next renewal.

`nfs4_schedule_state_renewal()` schedules the next run for roughly two thirds of the lease after the last renewal, with a minimum delay of five seconds. It records `NFS_CS_RENEWD` under `cl_lock`.

## Dependencies

This file depends on Linux workqueues, jiffies time helpers, SUNRPC client timeout APIs, and NFSv4 state/delegation helpers declared by `nfs4_fs.h` and `delegation.h`. It delegates protocol-specific renewal to `clp->cl_mvops->state_renewal_ops` rather than constructing RPCs directly.

## Integration Points

The state manager in `nfs4state.c` calls `nfs4_setup_state_renewal()` after client ID/session establishment; that helper uses `nfs4_set_lease_period()` and `nfs4_schedule_state_renewal()`. Delegation code feeds the renewal decision through `nfs_delegations_present()`, `nfs_expire_all_delegations()`, and `nfs_expire_unreferenced_delegations()`. RPC transport behavior is updated through `rpc_set_connect_timeout()`.

## Risks

- Lease timing is jiffies-based and protected by `cl_lock` only around schedule/lease updates; callers that modify `cl_last_renewal` must preserve the same assumptions.
- A missing renewal credential can mark the lease expired or expire delegations, so credential selection bugs can trigger avoidable recovery.
- The minimum five-second requeue delay prevents busy looping but can be too slow for very short lease periods if server behavior changes outside expected bounds.
- Non-transient asynchronous renewal failures skip immediate requeue and rely on state recovery paths, making correct error classification in `sched_state_renewal()` important.

## Test and Build Signals

This file is built as part of NFSv4 client support. Useful signals include successful NFSv4 mount establishment, repeated lease renewal without `NFS4CLNT_LEASE_EXPIRED`, delegation survival across idle periods, and clean cancellation during unmount. Kernel build coverage should include `CONFIG_NFS_V4`; runtime trace/debug output can be correlated with renewal RPCs and delegation expiry behavior.
