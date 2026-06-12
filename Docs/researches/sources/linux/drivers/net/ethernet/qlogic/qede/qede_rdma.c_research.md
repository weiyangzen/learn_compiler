# Research: sources/linux/drivers/net/ethernet/qlogic/qede/qede_rdma.c

## Purpose

`qede_rdma.c` bridges the QEDE Ethernet driver with the separate QEDR RDMA driver. It tracks Ethernet devices that support RDMA, lets QEDR register or unregister its callbacks, creates per-device workqueues for asynchronous RDMA notifications, forwards link/address/MTU/shutdown events, and handles recovery-specific cases where the RDMA side has already been partially removed.

## Important APIs and Data Structures

- Public support and lifecycle APIs: `qede_rdma_supported()`, `qede_rdma_dev_add()`, `qede_rdma_dev_remove()`, `qede_rdma_register_driver()`, and `qede_rdma_unregister_driver()`.
- Public event APIs: `qede_rdma_dev_event_open()`, `qede_rdma_dev_event_close()`, `qede_rdma_event_changeaddr()`, and `qede_rdma_event_change_mtu()`.
- Internal direct event handlers: `_qede_rdma_dev_add()`, `_qede_rdma_dev_remove()`, `_qede_rdma_dev_open()`, `_qede_rdma_dev_close()`, `qede_rdma_dev_shutdown()`, `qede_rdma_changeaddr()`, and `qede_rdma_change_mtu()`.
- Workqueue helpers: `qede_rdma_create_wq()`, `qede_rdma_destroy_wq()`, `qede_rdma_cleanup_event()`, `qede_rdma_get_free_event_node()`, `qede_rdma_handle_event()`, and `qede_rdma_add_event()`.
- Global state: `static struct qedr_driver *qedr_drv`, `qedr_dev_list`, and `qedr_dev_list_lock`.
- Per-device state lives in `edev->rdma_info`, including list entry, QEDR device pointer, event workqueue, reusable event work list, kref, completion, and `exp_recovery`.

## Control Flow

When QEDE probes a device, `qede_rdma_dev_add()` first checks `dev_info.common.rdma_supported`. Non-RDMA devices are ignored. During recovery it does not start QEDR because QEDR was not fully stopped. In normal mode it creates the per-device RDMA workqueue, initializes the device list entry, adds the device to the global list under `qedr_dev_list_lock`, and calls `_qede_rdma_dev_add()` if a QEDR driver is already registered.

When QEDR calls `qede_rdma_register_driver()`, the function installs the global callback table if none is registered, iterates all currently tracked QEDE RDMA-capable devices, calls the QEDR `add()` callback for each, and immediately sends an up notification if the netdev is running and operational. Unregistration removes QEDR devices for all tracked QEDE devices that have not already entered expected recovery and clears the global driver pointer.

Device removal has two modes. Normal removal destroys the event workqueue using kref/completion synchronization, removes the QEDR device unless expected recovery already did so, clears `qedr_dev`, deletes the global list entry, and drops the lock. Recovery removal only calls QEDR remove once and sets `exp_recovery`, preventing future queued events and duplicate removal.

Asynchronous events are added by `qede_rdma_add_event()`. It ignores devices in expected recovery, devices without a QEDR device, and devices whose workqueue is gone. It obtains a temporary kref unless destruction has begun, reuses or allocates an event node, fills the event and `edev` pointer, initializes work, queues it on the RDMA workqueue, and drops the kref. The worker dispatches `QEDE_UP`, `QEDE_DOWN`, `QEDE_CLOSE`, `QEDE_CHANGE_ADDR`, and `QEDE_CHANGE_MTU` to the corresponding locked notification helper.

## Dependencies

- Linux core facilities: PCI, netdevice state helpers, linked lists, mutexes, krefs, completions, workqueues, and GFP allocation modes.
- QEDR interface: `<linux/qed/qede_rdma.h>` provides `struct qedr_driver`, `enum qede_rdma_event`, event constants, and exported registration contracts.
- QEDE core: `qede.h` provides `struct qede_dev`, `rdma_info`, logging, and device info indicating RDMA support.

## Integration Points

- `qede_main.c` calls `qede_rdma_dev_add()` during probe and `qede_rdma_dev_remove()` during remove/recovery.
- Link updates call `qede_rdma_dev_event_open()` and `qede_rdma_dev_event_close()` when carrier changes.
- Netdevice notifier handling for address changes calls `qede_rdma_event_changeaddr()`.
- MTU-change code elsewhere in QEDE can call `qede_rdma_event_change_mtu()`.
- QEDR module integration uses the exported symbols `qede_rdma_register_driver()` and `qede_rdma_unregister_driver()`.

## Risks

- Global QEDR registration and per-device lists are serialized by `qedr_dev_list_lock`; any new direct QEDR callback path must respect that lock to avoid races with unregister/remove.
- Event workqueue destruction relies on kref synchronization to block new work while cleanup flushes and frees existing nodes. Incorrect kref use can lead to use-after-free or stalled teardown.
- Recovery behavior intentionally avoids duplicate QEDR remove/add. Mismanaging `exp_recovery` can either leak RDMA devices or remove them twice.
- Event nodes are reused when `work_pending()` is false; reinitializing work while another worker still owns the node would be unsafe if the pending/done state is misunderstood.
- Event allocation uses `GFP_ATOMIC`, so event delivery may be dropped under memory pressure.

## Test and Build Signals

- Build signals include successful compilation with QEDR interface headers and exported symbol resolution for QEDR.
- Runtime signals include QEDR registering after QEDE devices exist and discovering the correct number of RDMA functions, QEDE probing after QEDR is registered and calling QEDR `add()`, open/close/address/MTU notifications reaching QEDR, and clean unregister/remove without workqueue warnings.
- Recovery tests should verify that QEDR removal is not duplicated and that no new events are queued once `exp_recovery` is set.
- Stress signals include rapid link flaps, address/MTU changes, QEDR module unload during event activity, and QEDE device removal with pending RDMA work.
