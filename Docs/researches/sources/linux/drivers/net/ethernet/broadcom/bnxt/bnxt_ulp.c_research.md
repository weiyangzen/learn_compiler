# Research: sources/linux/drivers/net/ethernet/broadcom/bnxt/bnxt_ulp.c

## Purpose
`bnxt_ulp.c` manages BNXT upper-layer protocol integration through Linux auxiliary devices. It exposes services for RDMA and firmware-control auxiliary clients, shares MSI-X/stat-context resources, forwards HWRM messages, handles ULP suspend/resume and IRQ restart, dispatches async events, and creates/deletes auxiliary bus devices.

## Important APIs and Data Structures
- Exported ULP APIs include `bnxt_register_dev()`, `bnxt_unregister_dev()`, `bnxt_send_msg()`, and `bnxt_register_async_events()`.
- Internal lifecycle functions include `bnxt_aux_devices_init()`, `bnxt_aux_devices_add()`, `bnxt_aux_devices_del()`, `bnxt_aux_devices_uninit()`, `bnxt_auxdev_id_alloc()`, and `bnxt_auxdev_id_free()`.
- Resource helpers include `bnxt_get/set_ulp_msix_num()`, `bnxt_get_ulp_msix_num_in_use()`, `bnxt_get/set_ulp_stat_ctxs()`, `bnxt_get_ulp_stat_ctxs_in_use()`, and `bnxt_set_dflt_ulp_stat_ctxs()`.
- `struct bnxt_aux_device` names supported auxiliary device classes (`rdma` and `fwctl`), while `struct bnxt_aux_priv`, `struct bnxt_en_dev`, and `struct bnxt_ulp` are allocated and linked through `bp->aux_priv[]` and `bp->edev[]`.
- `bnxt_aux_dev_ids` is an IDA used to allocate stable auxiliary device ids.

## Control Flow
- `bnxt_aux_devices_init()` iterates auxiliary device types, skips RDMA if RoCE is unavailable, allocates aux private state, initializes an `auxiliary_device`, allocates `bnxt_en_dev` and `bnxt_ulp`, fills shared device information, and marks the state initialized.
- `bnxt_aux_devices_add()` publishes initialized auxiliary devices to the auxiliary bus and marks them active; failure uninitializes the device and may clear RoCE capability for RDMA.
- `bnxt_register_dev()` is called by an auxiliary client to install `bnxt_ulp_ops`, configure dual VNIC mode if the PF is open, record requested MSI-X vectors, and fill MSI-X entries.
- Stop/start paths iterate active auxiliary devices. RDMA clients with registered ops get suspend/resume callbacks; FWCTL is marked stopped but not suspended through ULP ops.
- IRQ stop/restart and async event paths use registered RDMA `bnxt_ulp_ops` callbacks with RCU or netdev-lock dereference protection.
- Delete/uninit paths remove active auxiliary devices and eventually release allocated `edev`, `ulp_tbl`, and aux private state through `bnxt_aux_dev_release()`.

## Dependencies
- Depends on Linux auxiliary bus, IDA, PCI, netdevice locking, RCU, bitmap/barrier primitives, IRQ/MSI-X structures, and BNXT HWRM helpers.
- Uses ULP ABI types from `<linux/bnxt/ulp.h>` and HSI types from `<linux/bnxt/hsi.h>`.
- BNXT core state supplies flags, ring/doorbell parameters, VNIC state, IRQ table, port identity, RoCE capability flags, and firmware reset state.

## Integration Points
- RDMA/RoCE auxiliary drivers register through `bnxt_register_dev()` and receive MSI-X vectors, async events, suspend/resume, and IRQ restart notifications.
- FWCTL receives an auxiliary device named `fwctl` and is treated specially in ULP stop/start.
- `bnxt_send_msg()` lets auxiliary clients send raw firmware messages through the BNXT HWRM transport.
- Async event registration updates firmware driver registration through `bnxt_hwrm_func_drv_rgtr()`.
- Resource helpers are used by BNXT core resource accounting and SR-IOV/RDMA interactions.

## Risks
- State transitions across `BNXT_ADEV_STATE_NONE`, `INIT`, and `ADD` must stay synchronized with auxiliary bus lifetime rules; after `auxiliary_device_init()`, cleanup must flow through uninit/release.
- ULP callback pointers are RCU-managed. Missing `synchronize_rcu()` or incorrect dereference context can race unregister with async events.
- MSI-X entry filling assumes `bp->irq_tbl` and requested vector counts are valid and sufficient.
- `bnxt_send_msg()` copies firmware responses up to caller-provided limits; callers must supply valid message/response buffers.
- FW reset and netdev open/close interactions can leave ULPs stopped or without IRQs if callbacks fail or are absent.

## Test and Build Signals
- Build coverage requires auxiliary bus and BNXT ULP headers.
- Runtime signals include RDMA auxiliary device creation, ULP register/unregister, PF open/close while RDMA is registered, firmware reset IRQ stop/restart, async event subscription, and raw HWRM message send.
- Error-path tests should cover missing IRQ table, insufficient stat contexts, auxiliary add failure, and firmware reset returning `-EBUSY` from `bnxt_send_msg()`.
