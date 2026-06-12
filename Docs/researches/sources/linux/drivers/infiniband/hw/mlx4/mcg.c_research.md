# Research: sources/linux/drivers/infiniband/hw/mlx4/mcg.c

## Purpose
`mcg.c` implements multicast group paravirtualization for mlx4 SR-IOV. The PF aggregates VF SA MCMember join/leave requests so that the physical port joins each multicast group only as needed, replies to VFs using their original records, tracks per-VF membership state, exposes multicast group state through sysfs, handles SA responses/timeouts, and cleans VF memberships during shutdown or client reregistration.

## Important APIs/Data Structures
- `struct mcast_group` is the central group state. It stores the current MCMember record, RB-tree node, mgid0 relocation list entry, per-VF membership state, pending request list, worker and timeout work, response MAD, last TID, sysfs attribute, refcount, and cleanup list node.
- `struct mcast_member` tracks each VF's member/not-member state, join-state bitmask, pending request count, and per-function pending list.
- `struct mcast_req` wraps one VF SA MAD request plus its owning group, function ID, pending-list nodes, and cleanup marker.
- `mlx4_ib_mcg_multiplex_handler()` consumes VF-originated MCMember SET/DELETE requests and queues them into group state.
- `mlx4_ib_mcg_demux_handler()` consumes wire-originated MCMember join/delete responses and schedules group processing.
- `mlx4_ib_mcg_port_init()` and `mlx4_ib_mcg_port_cleanup()` initialize and tear down per-port multicast demux state.
- `clean_vf_mcast()` clears or converts one VF's memberships into leave requests during VF shutdown.
- `mlx4_ib_mcg_init()` and `mlx4_ib_mcg_destroy()` create/destroy the global cleanup workqueue.

## Control Flow
A VF join or leave arrives through `mlx4_ib_mcg_multiplex_handler()`, called from `mad.c` while multiplexing an SA MAD from a tunnel QP. SET requests may create a group; DELETE requests require an existing one. The handler allocates `mcast_req`, acquires the group under `mcg_table_lock`, enforces `MAX_PEND_REQS_PER_FUNC`, links the request to both group and VF lists, increments group references for the request and worker, queues `mlx4_ib_mcg_work_handler()`, and releases the acquired group reference.

The group worker first processes any stored SA response. It validates the TID against `last_req_tid`, handles status failures by replying to the waiting VF, updates `group->rec` on success, transitions back to idle, and adjusts references for physical port membership changes. While idle, it drains pending VF requests. A leave is handled locally by validating membership bits, updating per-VF and aggregate counters, and immediately replying to the VF unless it is a cleanup request. A join either replies immediately if the physical port already has the requested join bits and record comparison succeeds, or sends a rewritten join to the SM with the PF port GID and a fresh demux TID. After pending requests, the worker computes physical leave bits with `get_leave_state()` and sends a DELETE to the SM if no VF still needs those bits.

SA responses from the wire enter `mlx4_ib_mcg_demux_handler()`. Normal responses find the group by MGID, store the response, mark it `MCAST_RESP_READY`, queue the worker, and release the acquired reference. Responses for mgid0-created groups may relocate the temporary group into the RB tree under the newly assigned MGID. Timeout work removes or unwinds the front pending request for a stuck join/leave, marks the group idle, and queues the worker to continue.

Cleanup calls `clean_vf_mcast()` for every VF, waits for groups to drain, flushes/destroys workqueues when requested, and force-removes any remaining RB-tree entries.

## Dependencies
This file depends on RDMA MAD/SA/SMI/cache definitions, Linux RB trees, workqueues, delayed work, jiffies, mutexes, atomics, and sysfs helpers. It relies on `mlx4_ib.h` for `struct mlx4_ib_demux_ctx`, `struct mlx4_ib_dev`, send helpers to wire/slave, demux TID generation, and sysfs multicast attribute hooks.

## Integration Points
`mad.c` calls `mlx4_ib_mcg_multiplex_handler()` for VF-originated SA MCMember requests and `mlx4_ib_mcg_demux_handler()` for SA responses from the wire. `mad.c` also invokes `mlx4_ib_mcg_port_init()` when allocating a demux context, `mlx4_ib_mcg_port_cleanup()` on client reregister or demux teardown, and `clean_vf_mcast()` when a VF tunnel is destroyed. `main.c` initializes the global multicast cleanup workqueue at module load and destroys it at module exit. Sysfs integration is delegated to `add_sysfs_port_mcg_attr()` and `del_sysfs_port_mcg_attr()`.

## Risks
The group lifecycle combines atomic refcounts, mutexes, RB-tree membership, sysfs attributes, workqueue items, delayed timeout work, and cleanup paths. Incorrect reference accounting can free a group while work or timeout handlers still hold it, or leak groups forever. `mgid0` relocation is race-sensitive because an SM-assigned MGID can collide with an existing group. Pending request cleanup must remove entries from both group and per-VF lists and keep `num_pend_reqs` accurate. The code trusts a maximum of `MAX_VFS` 80 while device `sqp_demux` and slave IDs must stay within that range. Cleanup waits only a bounded time for groups to drain, then force-cleans, so stuck SA responses can still leave warnings or lost VF replies. Record comparison is selective by SA comp mask; mistakes can allow incompatible VF joins to reuse an existing physical membership.

## Test/Build Signals
Build signals include successful compilation of the packed MCMember record layout, RB-tree helpers, workqueue cleanup, and cross-file send/sysfs prototypes. Runtime signals include VF MCMember SET creating one physical join, multiple VFs sharing a group without duplicate joins, partial/full join-state accounting, DELETE replies and physical leave only after the last VF leaves, mgid0 request relocation on SM response, timeout recovery after missing SM replies, sysfs group output showing state/refcount/members, cleanup on VF shutdown and client reregister, and clean module unload with no remaining groups or delayed work.
