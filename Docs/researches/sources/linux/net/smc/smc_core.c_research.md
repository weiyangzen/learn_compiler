# Research: sources/linux/net/smc/smc_core.c

## Purpose

`smc_core.c` implements the central SMC transport lifecycle for both SMC-R and SMC-D: link group creation and reuse, connection registration, send and receive buffer allocation, remote token management, link failover, and orderly or forced teardown. It is the file that ties negotiated CLC information to concrete runtime state in `struct smc_link_group`, `struct smc_link`, and `struct smc_connection`.

## Important APIs/data structures

- Global link-group registry: `smc_lgr_list`, `lgr_cnt`, and `lgrs_deleted` track SMC-R link groups and module shutdown progress.
- Connection registration: `smc_lgr_register_conn()`, `smc_lgr_unregister_conn()`, and the alert-token rbtree in `lgr->conns_all`.
- Link group lifecycle: `smc_conn_create()`, `smc_lgr_cleanup_early()`, `smc_lgr_terminate_sched()`, `smc_smcr_terminate_all()`, `smc_smcd_terminate_all()`, and `smc_conn_free()`.
- SMC-R link lifecycle: `smcr_link_init()`, `smcr_link_clear()`, `smcr_link_hold()`, `smcr_link_put()`, `smcr_link_down_cond_sched()`, and `smc_switch_conns()`.
- Buffer management: `smc_buf_create()`, `smcd_buf_attach()`, `smc_sndbuf_sync_sg_for_device()`, `smc_rmb_sync_sg_for_cpu()`, and internal helpers for SMC-R scatterlist mapping and SMC-D DMB allocation.
- Remote token APIs: `smc_rtoken_add()`, `smc_rtoken_delete()`, `smc_rtoken_set()`, `smc_rtoken_set2()`, and `smc_rmb_rtoken_handling()`.
- Netlink dump entry points: `smc_nl_get_sys_info()`, `smcr_nl_get_lgr()`, `smcr_nl_get_link()`, and `smcd_nl_get_lgr()`.

## Control flow

Connection establishment enters through `smc_conn_create()`. It chooses the SMC-R global link-group list or the selected SMC-D device list, searches for a reusable link group, and either registers the connection in the existing group or calls `smc_lgr_create()`. SMC-R creation allocates link-group WR memory, initializes LLC state, creates the first RoCE link with `smcr_link_init()`, and inserts the group in `smc_lgr_list`. SMC-D creation registers VLAN state if needed, records peer GID/device data, increments the device link-group count, and inserts the group into the device list.

SMC-R link initialization chooses v1 or v2 device fields from `struct smc_init_info`, obtains an IB device reference, initializes refcounts and link ids, sets up device CQs through `smc_ib_setup_per_ibdev()`, determines the GID, creates LLC link state, allocates a protection domain and queue pair, allocates WR memory, and marks the link `SMC_LNK_ACTIVATING`.

Buffer allocation starts with socket send or receive buffer size, compresses it into SMC buffer-size notation, tries to reuse an unused descriptor in the link group, and otherwise allocates a new SMC-R buffer or SMC-D DMB. SMC-R buffers are mapped over every usable link, and RMBs or virtual send buffers receive memory regions. SMC-D receive buffers are registered through ISM; loopback no-copy mode can attach a send buffer to a peer DMB.

Teardown can be delayed through `smc_lgr_schedule_free_work()` when the last connection leaves, or immediate through termination paths. Termination removes the group from lists, aborts remaining connections, signals DELETE LINK or SMC-D shutdown where possible, deactivates links, frees buffers, destroys workqueues, releases device references, and waits for link-group or link refcounts where module/device removal requires it.

## Dependencies

This file depends on `smc_core.h` for shared object layouts, `smc_ib.h` for RoCE device and queue-pair operations, `smc_llc.h` for SMC-R control flows, `smc_ism.h` for SMC-D device/DMB handling, `smc_wr.h` for work request memory and send paths, `smc_cdc.h` for cursor and CDC transmit state, `smc_close.h` for abort handling, and `smc_netlink.h`/`smc_stats.h` for diagnostics. It also uses kernel lists, rbtrees, workqueues, refcounts, wait queues, VLAN helpers, reboot notifiers, and RDMA verbs.

## Integration points

- Called by socket setup and negotiation code through `smc_conn_create()`, `smc_buf_create()`, `smcd_buf_attach()`, and `smc_rmb_rtoken_handling()`.
- Called by SMC-R device events from `smc_ib.c` through `smcr_port_add()`, `smcr_port_err()`, and `smc_smcr_terminate_all()`.
- Called by SMC-D device events from `smc_ism.c` through `smc_smcd_terminate()` and `smc_smcd_terminate_all()`.
- Supplies state to generic netlink through dump functions registered in `smc_netlink.c`.
- Coordinates link reconfiguration and remote rkey updates with `smc_llc.c`.
- Uses reboot notification to shut down SMC state before unregistering IB and ISM clients.

## Risks

- Link group and connection state is guarded by multiple locks (`smc_lgr_list.lock`, per-device `lgr_lock`, `conns_lock`, buffer semaphores, and LLC locks); lock ordering mistakes can deadlock reconfiguration or teardown.
- `smc_switch_conns()` walks an rbtree while dropping and reacquiring locks around per-socket operations, so stale state and refcount correctness are critical.
- SMC-R buffer reuse depends on `used`, memory registration flags, and remote DELETE_RKEY completion; failed registration marks descriptors unreusable.
- SMC-D VLAN registration and DMB registration are reference-counted against device operations; missed puts can leak device VLAN state.
- Termination paths can be invoked from device removal, peer events, reboot, and connection close; duplicate teardown is mitigated by `terminating`, `freeing`, and refcounts but remains high risk.

## Test/build signals

- Build coverage requires SMC-R, SMC-D, RDMA verbs, netlink, and optional SMCv2 paths to compile because this file spans all of them.
- Useful runtime signals include successful creation and reuse of SMC-R and SMC-D link groups, fallback-free data transfer, buffer-size downgrade statistics, link add/delete behavior, and clean module unload or reboot shutdown.
- Netlink commands for system info, SMC-R link groups/links, and SMC-D link groups should return coherent ids, connection counts, buffer allocation totals, and v2 attributes.
- Fault tests should exercise RoCE port loss, SMC-D device removal, peer shutdown events, memory registration failures, and last-connection delayed free behavior.
