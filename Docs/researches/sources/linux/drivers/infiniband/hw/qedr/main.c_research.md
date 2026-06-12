# Research: sources/linux/drivers/infiniband/hw/qedr/main.c

## Purpose
`main.c` is the qedr provider's lifecycle and RDMA-device registration file. It registers with the QEDE RDMA client interface, allocates CNQ/status-block resources, initializes QED RDMA hardware state, requests interrupts, publishes `ib_device_ops`, translates async hardware events, and handles network-device notifications.

## Important APIs/Data Structures
- Module entry points: `qedr_init_module` and `qedr_exit_module` call `qede_rdma_register_driver` and `qede_rdma_unregister_driver` using `qedr_drv`.
- Device lifecycle callbacks in `qedr_drv`: `qedr_add`, `qedr_remove`, and `qedr_notify`.
- RDMA ops tables: shared `qedr_dev_ops`, iWARP-specific `qedr_iw_dev_ops`, and RoCE-specific `qedr_roce_dev_ops` are attached to `dev->ibdev`.
- Main objects: `struct qedr_dev`, `struct qedr_cnq`, `struct qedr_device_attr`, `struct qed_sb_info`, `struct qed_chain`, and `struct qed_rdma_events`.
- Sysfs attributes: `hw_rev` and `hca_type` are exposed through `qedr_attr_group`.

## Control Flow
- Module init registers a `qedr_driver` with QEDE. QEDE invokes `qedr_add` with QED, PCI, and netdev handles.
- `qedr_add` allocates the `ib_device`, retrieves QED RDMA ops, fills device info, applies iWARP CMT policy, stores RDMA context, sizes CNQs, sets PCI atomic capability, allocates software/DMA resources, initializes hardware, requests IRQs, registers the ib_device, and dispatches port-active if Ethernet is up.
- Resource allocation creates SGID storage, xarrays, the iWARP workqueue when needed, status blocks, and CNQ chains. Error labels unwind in reverse order.
- `qedr_init_hw` builds CNQ PBL descriptors, registers affiliated/unaffiliated event callbacks, calls `rdma_init`, adds an RDMA user/DPI, stores doorbell information, and copies hardware capabilities through `qedr_set_device_attr`.
- `qedr_irq_handler` acknowledges a status block, consumes CNQ entries containing CQ handles, invokes CQ completion handlers, advances notification counters, updates the firmware CNQ producer, and re-enables interrupts.
- `qedr_affiliated_event` maps firmware RoCE/iWARP async events to ib_core CQ/QP/SRQ events and dispatches them through object event handlers.
- `qedr_notify` handles QEDE link, close, address-change, and MTU-change events by dispatching ib_core events, updating SGID/MAC filters, or warning about iWARP MTU reload requirements.

## Dependencies
- Depends on RDMA core, uverbs, iWARP CM, MAD, netdevice, PCI, IOMMU, QED common/RDMA/chain APIs, `qedr.h`, `verbs.h`, `qedr_iw_cm.h`, and `rdma/qedr-abi.h`.
- Calls many QED lower-layer operations through `dev->ops`, including interrupt setup, status-block init/release, chain allocation, RDMA init/stop/add/remove user, CNQ producer update, MAC filter changes, and iWARP engine affinity.
- Uses xarray for QP/SRQ lookup, DMA coherent memory for status blocks, MSI-X IRQs, and ib_core registration APIs.

## Integration Points
- Publishes the common verbs implemented in `verbs.o` and protocol-specific callbacks from `qedr_iw_cm.c` and `qedr_roce_cm.c` through `ib_device_ops`.
- Serves as the bridge between the Ethernet driver (`qede_rdma_register_driver`) and RDMA core (`ib_register_device`).
- CNQ interrupt handling is the completion-notification path feeding CQ handlers used by user and kernel consumers.
- MAC address changes update both the local SGID table and the LL2 filter used by RoCE GSI traffic.

## Risks
- Initialization has many staged resources; missing an unwind step can leak DMA memory, IRQs, workqueues, or QED hardware users.
- CNQ handling dereferences firmware-provided CQ handles and depends on `QEDR_CQ_MAGIC_NUMBER` plus destroy synchronization to avoid use-after-free.
- Async event dispatch mixes direct pointer handles for CQs/QPs and xarray lookup for SRQs; handle interpretation errors can misroute events.
- Global `qed_ops` is used by the IRQ handler, so driver-wide operation pointer lifetime must remain valid while IRQs are installed.
- iWARP CMT and MTU behavior has policy constraints that can surprise runtime reconfiguration.

## Test/Build Signals
- Build with `CONFIG_INFINIBAND_QEDR` and ensure all `ib_device_ops` callback signatures match the RDMA core version.
- Load/unload tests should verify `qedr_add`/`qedr_remove` cleanly register and unregister with no IRQ, DMA, xarray, or workqueue leaks.
- Interrupt tests should create CQs, arm them, generate completions, and verify CQ handlers run and destroy waits are respected.
- Link-change and MAC-change tests should produce `IB_EVENT_PORT_ACTIVE`, `IB_EVENT_PORT_ERR`, and `IB_EVENT_GID_CHANGE` as appropriate.
