# Research: sources/linux/net/rds/ib_rdma.c

## Purpose
`ib_rdma.c` implements the RDS/IB memory-region layer: binding local IPv4 addresses to IB devices, moving connections between device and no-device lists, creating and draining MR pools, and registering/freeing transport-private MRs for core RDS RDMA APIs.

## Important APIs/Data Structures
Key entry points are `rds_ib_get_device`, `rds_ib_update_ipaddr`, `rds_ib_add_conn`, `rds_ib_remove_conn`, `rds_ib_get_mr`, `rds_ib_free_mr`, `rds_ib_flush_mr_pool`, `rds_ib_create_mr_pool`, `rds_ib_destroy_mr_pool`, `rds_ib_mr_init`, and `rds_ib_mr_exit`. The file manipulates `struct rds_ib_device`, `struct rds_ib_mr`, `struct rds_ib_mr_pool`, `struct rds_ib_ipaddr`, global `rds_ib_devices`, `ib_nodev_conns`, and the `rds_ib_mr_wq` workqueue. Pool queues are split across lockless `free_list`, `drop_list`, and `clean_list`, with counters for total items, dirty MRs, and pinned pages.

## Control Flow
Device lookup walks the RCU-protected IB device and address lists and takes a device reference on match. Address updates remove stale address ownership from an old device before adding it to the new one. Connection attach/detach moves `ic->ib_node` between `ib_nodev_conns` and the device connection list under nested locks. MR free paths either schedule ODP deregistration work or return fast-reg MRs to the pool and possibly queue a flush. `rds_ib_flush_mr_pool` serializes flushers with `flush_lock`, opportunistically hands a clean MR back to waiters, unregisters dirty entries, requeues reusable MRs, and fixes accounting.

## Dependencies
This file includes `rds_single_path.h`, `ib_mr.h`, and `rds.h`, and depends on RDMA verbs helpers such as `ib_dma_*`, `ib_reg_user_mr`, `ib_dereg_mr`, and `ib_advise_mr`. It calls transport-specific helpers declared outside the listed file set, including FRMR registration/unregistration and device refcount helpers.

## Integration Points
Core `rdma.c` reaches this file through `struct rds_transport` MR callbacks: get, sync, free, and flush. `ib_send.c` uses `rds_ib_get_lkey` for ODP sends. Connection-management code supplies `rds_ib_device` lifetime and calls add/remove connection hooks.

## Risks
The highest-risk areas are pinned-page accounting, MR refcount/device refcount balance, and list migration between lockless and locked queues. ODP MRs skip page pinning and DMA sync, so mixed ODP/non-ODP paths must preserve their separate cleanup rules. `rds_ib_flush_goal` only frees all entries on full flush, so pool pressure behavior depends on dirty and pinned thresholds rather than gradual item-count trimming.

## Test/Build Signals
Useful build signals are `CONFIG_RDS_RDMA`, RDMA core headers, and successful compilation of IB MR callbacks. Runtime signals include `rds_ib_stats` MR reuse/flush/depleted counters, warnings on nonzero `item_count` or `free_pinned` during pool destruction, and failures from `rds_ib_get_mr` such as `-ENODEV`, `-EOPNOTSUPP`, or registration errors.
