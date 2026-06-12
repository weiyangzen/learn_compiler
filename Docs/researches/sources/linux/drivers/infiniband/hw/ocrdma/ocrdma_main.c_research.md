# Research: sources/linux/drivers/infiniband/hw/ocrdma/ocrdma_main.c

## Purpose
`ocrdma_main.c` is the module and device-lifecycle entry point for the OCRDMA RoCE driver. It registers the driver with the BE RoCE NIC layer, allocates and registers an RDMA `ib_device`, wires RDMA core operation callbacks, creates sysfs attributes, initializes hardware/resources/statistics, dispatches link and shutdown events, and performs orderly removal.

## Important APIs and Data Structures
- Module entry/exit: `ocrdma_init_module()` and `ocrdma_exit_module()`.
- BE RoCE driver callbacks: `ocrdma_add()`, `ocrdma_remove()`, and `ocrdma_event_handler()` are installed in `struct ocrdma_driver ocrdma_drv`.
- RDMA core operation tables: `ocrdma_dev_ops` provides standard verbs operations, and `ocrdma_dev_srq_ops` adds SRQ operations for supported ASICs.
- Device registration helper: `ocrdma_register_device()` sets node GUID, node description, parent device, port count, completion vectors, DMA segment size, netdev binding, and calls `ib_register_device()`.
- Resource helpers: `ocrdma_alloc_resources()` allocates CQ/QP tables, STAG array, PD pool, stats resources, and locks; `ocrdma_free_resources()` releases them.
- Sysfs attributes: `hw_rev` and `hca_type` expose PCI vendor and model number through the RDMA device.

## Control Flow
- Module load calls `ocrdma_init_debugfs()` first, then registers `ocrdma_drv` with `be_roce_register_driver()`.
- Device add allocates an embedded `struct ocrdma_dev` through `ib_alloc_device()`, allocates a shared mailbox command buffer, copies NIC information, derives the device ID from the PCI function, initializes hardware with `ocrdma_init_hw()`, allocates software resources, initializes service level, registers the RDMA device, queries link state, creates per-port debugfs stats, starts delayed interrupt-moderation work, and logs successful load.
- Failure paths in `ocrdma_add()` unwind in reverse: free software resources, clean hardware, free mailbox command memory, and deallocate the RDMA device.
- Device remove cancels delayed EQD work, unregisters the RDMA device to stop clients, removes debugfs stats, frees driver resources, cleans hardware, and frees the RDMA device container.
- Link updates dispatch `IB_EVENT_PORT_ACTIVE` or `IB_EVENT_PORT_ERR`, with first-link initialization suppressing an initial down notification.
- BE shutdown events dispatch port error and then remove the device.

## Dependencies
- Kernel module, IDR, netdevice, IPv6 address configuration, and sysfs/device APIs.
- RDMA core headers for verbs, user verbs, MADs, device registration, immutable port data, and event dispatch.
- Local modules: `ocrdma.h`, `ocrdma_verbs.h`, `ocrdma_ah.h`, `be_roce.h`, `ocrdma_hw.h`, `ocrdma_stats.h`, and the user ABI header.
- Hardware helpers from `ocrdma_hw.c` and debugfs/stat helpers from `ocrdma_stats.c`.
- BE RoCE NIC layer provides device discovery, removal, shutdown events, PCI/netdev metadata, interrupt information, and ABI version matching.

## Integration Points
- Registers the verbs callbacks that higher RDMA layers use for allocation, QP/CQ/MR operations, posting, polling, MAD processing, mmap, and AH handling.
- Binds the RDMA device to the NIC netdev with `ib_device_set_netdev()`, making RoCE GID and network-device behavior visible to RDMA core.
- Calls into hardware init/cleanup and resource mailbox support through `ocrdma_hw.h`.
- Calls into stats lifecycle functions so debugfs entries exist only after the device is registered and are removed before hardware teardown.
- Exports `ocrdma_update_link_state()` for hardware async link processing in `ocrdma_hw.c`.

## Risks
- The remove path depends on ordering: delayed work must stop before hardware queues are destroyed, and RDMA clients must be unregistered before resources disappear.
- `ocrdma_alloc_resources()` calls `ocrdma_alloc_pd_pool()` before stats allocation; on later allocation failure, cleanup uses `ocrdma_free_resources()` and hardware cleanup to release the PD pool.
- SRQ operations are registered only for `OCRDMA_ASIC_GEN_SKH_R`; incorrect ASIC detection would expose unsupported verbs or hide supported ones.
- Initial link-down handling intentionally suppresses the first down event before link status initialization, which can affect consumers expecting an immediate port error.
- The sysfs `hw_rev` field prints the PCI vendor value rather than an ASIC revision, so naming may be misleading even if ABI-compatible.

## Test and Build Signals
- Build signals include successful initialization of `struct ib_device_ops` with all referenced callbacks and correct availability of BE RoCE registration symbols.
- Module-load testing should show debugfs root creation, BE driver registration, device add, hardware initialization, RDMA device registration, stats creation, and delayed work scheduling.
- Removal testing should verify no use-after-free from EQD delayed work, debugfs reads, or RDMA client callbacks after `ib_unregister_device()`.
- Link-event testing should confirm active/error IB events are dispatched after initial link state is known.
