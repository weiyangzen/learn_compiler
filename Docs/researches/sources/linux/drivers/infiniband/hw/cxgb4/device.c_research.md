# Research: sources/linux/drivers/infiniband/hw/cxgb4/device.c

## Purpose

`device.c` is the module and ULD integration layer for iw_cxgb4. It registers the RDMA upper-layer driver with cxgb4, reacts to adapter state changes, allocates and tears down `struct c4iw_dev`, opens/closes RDMA hardware resources, dispatches received CPL/AN packets, exposes debugfs views, maintains WR timing logs, and handles doorbell flow-control/recovery notifications.

## Important APIs/Data Structures

- `struct cxgb4_uld_info c4iw_uld_info` binds the driver name, queue counts, RX handler, add callback, state-change callback, and control callback to cxgb4.
- Global module state includes `uld_ctx_list`, `dev_mutex`, `reg_workq`, `c4iw_debugfs_root`, and module parameters controlling T5 doorbell flow control/coalescing and WR logging.
- `struct uld_ctx` tracks low-level device info, list membership, the allocated `c4iw_dev`, and deferred registration work.
- `struct c4iw_dev` contains the IB device, resource device, QP/CQ/MR/TID xarrays, doorbell state, flow-control list, debugfs root, and waitqueue.
- `struct c4iw_rdev` owns low-level adapter info, resource pools, BAR mappings, status page, stats, WR log, and cleanup workqueue.
- Debugfs support produces QP, STAG/MR, endpoint, stats, and WR-log files from local xarray/debug structures.

## Control Flow

Module initialization calls `c4iw_cm_init()`, creates a debugfs root, creates a single-thread registration workqueue, and registers `c4iw_uld_info` with cxgb4. Module exit removes all live devices/contexts, destroys the registration workqueue, unregisters from cxgb4, terminates CM, and removes debugfs.

`c4iw_uld_add()` allocates a ULD context, copies low-level device information, links it into `uld_ctx_list`, and logs queue IDs. It does not allocate the RDMA device immediately.

`c4iw_uld_state_change()` creates and registers the RDMA device on `CXGB4_STATE_UP` by calling `c4iw_alloc()` and queuing `c4iw_register_device()`. It removes the device on DOWN/DETACH. On fatal/recovery states it marks `T4_FATAL_ERROR`, dispatches `IB_EVENT_DEVICE_FATAL`, and removes the device.

`c4iw_alloc()` validates RDMA resource availability, allocates an `ib_device`, copies low-level device info, derives hardware queue limits, maps BAR2 or on-chip queue memory, opens `rdev` resources with `c4iw_rdev_open()`, initializes xarrays/locks/waitqueues/debugfs, and sets available adapter IRD.

`c4iw_rdev_open()` initializes the kernel device ucontext, validates hardware assumptions for user doorbell/CQ densities, QP/CQ ID ranges, host page size, and STAG availability, initializes resource ID tables and PBL/RQT/OCQP pools, allocates the status page, optionally allocates the WR log, creates the free workqueue, and initializes pool completions/krefs. `c4iw_rdev_close()` reverses those steps and waits for pool cleanup completions.

`c4iw_uld_rx_handler()` converts ingress descriptors or gather lists into skbs, detects async notifications (`CXGB4_MSG_AN`) and calls `c4iw_ev_handler()`, handles raw RX packet gather-list mismatch through `recv_rx_pkt()`, then dispatches by opcode through `c4iw_handlers[]`.

Doorbell control events enter `c4iw_uld_control()`. DB full stops queues and disables doorbells or sets status-page `db_off`; DB empty resumes queues in chunks and rings pending SQ/RQ doorbells; DB drop performs recovery by flushing EQ cache, collecting referenced QPs, synchronizing SQ/RQ producer indices with firmware, waiting for DBFIFO drain, then returning to stopped state for resume.

## Dependencies

This file depends on Linux module/debugfs/seq_file/uaccess/PCI/DMA/xarray/workqueue primitives, RDMA core device/event APIs, and Chelsio cxgb4 ULD APIs. It includes the shared driver declarations in `iw_cxgb4.h` and uses CM handlers exported from `cm.c`, event handling from `ev.c`, resource/pool helpers declared in the header, and QP/CQ/MR structures for debugfs and recovery.

## Integration Points

- cxgb4 calls `add`, `rx_handler`, `state_change`, and `control` through `c4iw_uld_info`.
- CM initialization/termination and RX dispatch connect this file to `cm.c`.
- Async notifications call `c4iw_ev_handler()` from `ev.c`.
- Resource operations call `c4iw_init_resource()`, PBL/RQT/OCQP pool create/destroy, and ID put/get helpers from other driver files.
- RDMA-core device registration is deferred through `c4iw_register_device()` and reversed through `c4iw_unregister_device()`.
- Debugfs readers inspect `dev->qps`, `dev->mrs`, `dev->hwtids`, `dev->stids`, and `rdev->stats`.

## Risks

- `c4iw_init_module()` returns `-ENOMEM` if `reg_workq` creation fails after `c4iw_cm_init()` succeeded, but this function does not call `c4iw_cm_term()` on that failure path in this file.
- BAR2/on-chip memory mapping failure paths deallocate the IB device but must stay paired with later `iounmap()` only when mappings succeeded.
- Device teardown waits for empty TID xarrays and warns on non-empty QP/CQ/MR state; leaked references elsewhere can stall or leave warnings.
- Doorbell recovery collects QP references under xarray lock and then operates outside it; correctness depends on refcount discipline in QP code.
- RX handler must distinguish inline descriptors, async notifications, normal gather-list packets, and unexpected FL contents; misclassification drops or misroutes CPLs.
- Debugfs dumps walk live objects and socket address state; locking/refcount assumptions must match the xarray owners.

## Test/Build Signals

- Build should validate module init/exit, debugfs file operations, ULD callback signatures, and RDMA-core API compatibility.
- Runtime smoke should include adapter UP/DOWN/DETACH/FATAL transitions, ULD registration/unregistration, RDMA device registration, and debugfs creation/removal.
- RX tests should cover inline CPL descriptors, gather-list CPLs, async notification to `c4iw_ev_handler()`, and raw SYN packet processing fallback.
- Doorbell tests should force DB full/empty/drop notifications and verify queue stop, chunked resume, recovery synchronization, and stats increments.
- Resource-open tests should cover unsupported density/range/page-size cases, missing STAG/PBL/RQT/QP/CQ resources, pool allocation failures, and status-page allocation failure.
