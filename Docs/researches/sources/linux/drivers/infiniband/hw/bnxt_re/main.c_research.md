# Research: sources/linux/drivers/infiniband/hw/bnxt_re/main.c

## Purpose

`main.c` is the top-level Broadcom NetXtreme-E RoCE driver entry point. It binds the RoCE auxiliary driver to the `bnxt_en` Ethernet device, creates and tears down the `ib_device`, brokers HWRM commands through the L2 driver, manages MSI-X notification resources, and translates firmware/network events into RDMA core events.

The file owns the device lifecycle: probe, complete initialization, IB registration, suspend/recovery removal, resume/reinitialization, shutdown, and module registration. It also configures chip context, doorbell BAR offsets, DBR pacing, SR-IOV resource limits, congestion control defaults, debugfs hooks, restrack reporting, and async event handling.

## Important APIs/Data Structures

Key exported or externally used APIs include `bnxt_re_hwrm_alloc_vnic()`, `bnxt_re_hwrm_cfg_vnic()`, `bnxt_re_hwrm_free_vnic()`, `bnxt_re_hwrm_qcaps()`, and `bnxt_re_pacing_alert()`. The driver entry points are carried by `bnxt_re_driver`, an `auxiliary_driver` with `.probe`, `.remove`, `.shutdown`, `.suspend`, and `.resume`.

Important local structures and tables:

- `bnxt_re_dev`: allocated with `ib_alloc_device()` and populated with `netdev`, `en_dev`, `qplib_res`, `rcfw`, `qplib_ctx`, queue/resource counters, DCB workqueue state, pacing state, and IB-visible state.
- `bnxt_re_en_dev_info`: stored as auxiliary driver data and used as the bridge from bnxt_en ULP callbacks back to `bnxt_re_dev`.
- `bnxt_re_ulp_ops`: registers async notifier and IRQ stop/restart callbacks with the Ethernet driver.
- `bnxt_re_dev_ops`: the RDMA verbs operation table for PD, MR, CQ, QP, SRQ, AH, GID, mmap, stats, MAD, and flow operations.
- `restrack_ops`: RDMA netlink resource reporting and raw context dump hooks for MR, CQ, QP, and SRQ.
- `bnxt_re_dcb_work`: async DCB change work item used to update QP1 ToS/DSCP through `bnxt_qplib_modify_qp()`.

## Control Flow

Module initialization registers debugfs support and the auxiliary driver. Probe allocates `bnxt_re_en_dev_info`, stores it on the auxiliary device, then calls `bnxt_re_add_device()`. Device add allocates `bnxt_re_dev`, publishes it under RTNL protection, runs `bnxt_re_dev_init()`, registers the IB device with `bnxt_re_ib_init()`, and enables congestion control where supported.

`bnxt_re_dev_init()` is the core initialization path. It registers with bnxt_en, validates that at least two MSI-X vectors were reserved, builds chip context, maps the doorbell BAR, allocates notification queue record memory, allocates and enables the RCFW channel, optionally initializes DBR pacing, queries firmware capabilities, sets resource limits, allocates hardware context tables where needed, allocates stats context, initializes firmware, allocates qplib resources and NQs, enables NQs, initializes DCB/debugfs/async event state, reads VPD for PFs, and allocates optional RoCE mirror stats.

Teardown is flag-driven through `bnxt_re_dev_uninit()`. It removes debugfs, unregisters async events, destroys DCB workqueue, frees stats and GID contexts, disables initialized NQs, frees allocated qplib resources, deinitializes firmware, frees context tables, disables/frees the RCFW channel and CREQ ring, deinitializes DBR pacing, frees NQR memory, destroys chip context, and unregisters from bnxt_en on complete removal. The same function is reused for full removal and recovery-oriented removal, with `op_type` controlling final netdev unregister behavior.

Suspend checks for firmware fatal state, marks the RCFW/device as detached, wakes waiters, notifies QPs, snapshots pacing state if needed, removes the RDMA device for recovery, and clears the published `rdev`. Resume calls the same add path with post-recovery init.

## Dependencies

This file depends on Linux module, PCI, netdevice, auxiliary bus, RDMA core, RDMA netlink, uverbs, net IPv6 address helpers, DCB, and bnxt ULP/HWRM interfaces. Internal dependencies include `roce_hsi.h`, `qplib_res.h`, `qplib_sp.h`, `qplib_fp.h`, `qplib_rcfw.h`, `bnxt_re.h`, `ib_verbs.h`, `bnxt.h`, `hw_counters.h`, and `debugfs.h`.

The file delegates most hardware-specific operations to qplib: RCFW channel setup, firmware initialization, context table allocation, NQ allocation/enabling, DPI/PD/GID resources, QP modification, stats DMA allocation, congestion control commands, and resource limit programming.

## Integration Points

The bnxt_en integration is through `bnxt_register_dev()`, `bnxt_unregister_dev()`, `bnxt_send_msg()`, `bnxt_register_async_events()`, bnxt MSI-X entries, and bnxt ULP callbacks for IRQ restart/stop and HWRM async notifications. HWRM requests in this file allocate/free/configure VNICs, query function config/capabilities, query HWRM version, allocate/free rings, and allocate/free statistics contexts.

The RDMA core integration is through `ib_register_device()`, `ib_unregister_device()`, `ib_set_device_ops()`, `ib_device_set_netdev()`, async IB events, sysfs device attributes, uverbs ABI registration, and RDMA netlink restrack callbacks.

The qplib integration is central: `bnxt_re_dev_init()` wires `rdev->qplib_res.rcfw`, `rdev->rcfw.res`, `rdev->qplib_res.cctx`, and `rdev->qplib_res.dattr` so the fast path, resource manager, and firmware command layer share a single hardware context.

## Risks

Initialization has many partially completed states, so flag correctness is critical. A missing flag update or duplicated cleanup can leak rings, IRQs, coherent DMA memory, mapped BARs, stats contexts, or qplib tables. Conversely, clearing state too early can make recovery paths dereference freed `rdev`, `nqr`, or chip context.

RTNL locking in `bnxt_re_update_en_info_rdev()` is important because bnxt_en callbacks can use the published `rdev` pointer. Any future changes that publish or clear this pointer outside the documented pattern risk use-after-free during IRQ or async event callbacks.

DBR pacing touches GRC/window registers, delayed work, shared user-visible pacing data, and congestion alarm state. Incorrect locking around `dbq_lock`, delayed work cancellation, or FIFO occupancy reads can leave stale pacing state visible to user mappings or running after device teardown.

Recovery and firmware fatal handling depend on setting both `ERR_DEVICE_DETACHED` in `rcfw.cmdq.flags` and `BNXT_RE_FLAG_ERR_DEVICE_DETACHED` in `rdev->flags`, then waking command waiters. Missing that ordering can cause slow-path commands to sleep until timeout against a detached device.

Resource limit logic differs by PF/VF, chip generation, and whether L2 manages RoCE VF resources. Errors here can overcommit firmware tables or starve VFs.

## Test/Build Signals

Build coverage should include the bnxt_re driver with auxiliary bus, bnxt_en ULP support, RDMA core, user access, and the relevant debugfs/stats configuration. Compile-time signals include operation table signature matches for `ib_device_ops`, auxiliary driver callbacks, HWRM structs, and qplib APIs.

Runtime signals include successful auxiliary probe, `"Device registered with IB successfully"`, correct MSI-X vector count, CREQ/NQ IRQ allocation, successful RCFW initialization, `ibv_devinfo` visibility, netdev association on port 1, and clean remove/suspend/resume without command timeout warnings.

Negative-path tests should cover low MSI-X vectors, HWRM query failure, RCFW enable failure, NQ allocation failure, DBR pacing query/fifo failure, firmware fatal suspend, and full remove after partial initialization. RDMA netlink restrack can validate that MR/CQ/QP/SRQ fill hooks return sane driver attributes and raw contexts when context reads are permitted.
