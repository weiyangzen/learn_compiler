# Research: sources/linux/drivers/net/ethernet/broadcom/cnic.c

## Purpose

This file implements the QLogic/Broadcom CNIC core driver that attaches to `bnx2` and `bnx2x` Ethernet devices and exposes offload services for upper-layer protocols. It owns CNIC device discovery, ULP registration, hardware start/stop, kernel work/completion queue handling, UIO L2 ring exposure, iSCSI/FCoE offload command dispatch, and the built-in L4 connection manager used by iSCSI path setup.

## Important APIs/Data Structures

- Module entry and exit are `cnic_init()` and `cnic_exit()`, which register/unregister the netdevice notifier and manage the single-threaded `cnic_wq`.
- The exported ULP-facing registration API is `cnic_register_driver()` and `cnic_unregister_driver()`. Per-device ULP binding is handled by `cnic_register_device()` and `cnic_unregister_device()` through function pointers installed in each `struct cnic_dev`.
- `cnic_bnx2_ops` and `cnic_bnx2x_ops` are the Ethernet-driver callback tables. They route interrupt/service callbacks to `cnic_service_bnx2()` or `cnic_service_bnx2x()` and control requests to `cnic_ctl()`.
- `struct cnic_local` is the main private state container. This file fills its hardware method table (`start_hw`, `stop_hw`, `alloc_resc`, `setup_pgtbl`, `enable_int`, `close_conn`, and related callbacks), queue pointers, status block pointers, context tables, ULP handles, and connection-manager tables.
- `struct cnic_dma`, `struct kcq_info`, `struct cnic_context`, `struct cnic_iscsi`, and `struct cnic_uio_dev` are the major resource containers used for DMA pages, KCQ state, per-connection offload context, iSCSI per-connection backing memory, and UIO-mapped L2 rings.
- `struct cnic_sock` objects in `cp->csk_tbl` hold L4 connection-manager state. The file uses flags such as `SK_F_INUSE`, `SK_F_CONNECT_START`, `SK_F_OFFLD_SCHED`, `SK_F_OFFLD_COMPLETE`, `SK_F_PG_OFFLD_COMPLETE`, `SK_F_CLOSING`, and `SK_F_HW_ERR` to coordinate offload and teardown.
- `cnic_id_tbl` bitmaps allocate connection IDs and local ports. `cnic_alloc_new_id()`, `cnic_alloc_id()`, and `cnic_free_id()` are used for iSCSI CIDs, FCoE CIDs, and the CNIC local TCP port range.

## Control Flow

- Device discovery is notifier-driven. `cnic_netdev_event()` looks up an existing CNIC device with `cnic_from_netdev()` or creates one on `NETDEV_REGISTER` through `is_cnic_dev()`, which recognizes `bnx2` and `bnx2x` by `ethtool` driver name and calls `init_bnx2_cnic()` or `init_bnx2x_cnic()`.
- Device initialization installs a hardware-specific method table. `init_bnx2_cnic()` configures BNX2 queue submission, big-endian page-table setup, BNX2 start/stop paths, and BNX2 close handling. `init_bnx2x_cnic()` configures BNX2X KWQE handling, little-endian page-table setup, BNX2X context setup, IGU/MSI-X helpers, and optional FCoE capability limits.
- Link-up startup flows from `NETDEV_UP` to `cnic_register_netdev()`, `cnic_start_hw()`, and `cnic_ulp_start()`. `cnic_start_hw()` acquires PCI references, allocates DMA/UIO/context resources, starts chip-specific hardware, opens the connection manager, marks `CNIC_F_CNIC_UP`, and enables interrupts.
- Link-down teardown flows from `NETDEV_GOING_DOWN` to `cnic_ulp_stop()`, `cnic_stop_hw()`, and `cnic_unregister_netdev()`. `cnic_stop_hw()` waits briefly for open UIO users, shuts down L2 rings, stops the connection manager, removes the internal L4 ULP, frees resources, and drops the PCI reference.
- KWQ submission differs by hardware. `cnic_submit_bnx2_kwqes()` copies KWQEs into the driver-owned BNX2 KWQ ring and rings the producer doorbell. `cnic_submit_bnx2x_kwqes()` classifies by KWQE layer and dispatches to iSCSI/L4 or FCoE handlers, many of which build 16-byte slow-path ramrods with `cnic_submit_kwqe_16()`.
- KCQ service is interrupt driven. `cnic_get_kcqes()` drains up to `MAX_COMPLETED_KCQE` completions, respecting chained KCQEs. `service_kcqes()` groups completions by layer, forwards them to the matching ULP through `indicate_kcqes()`, and returns ramrod credits through `cnic_spq_completion()`.
- BNX2 interrupt service uses `cnic_service_bnx2_queues()` directly from the Ethernet callback or via `cnic_service_bnx2_msix()`. BNX2X uses `cnic_doirq()` and `cnic_service_bnx2x_bh_work()` to drain iSCSI and, when supported, FCoE event queues before rearming the IGU status block.
- The L4 connection manager starts in `cnic_cm_open()`. It allocates `csk_tbl`, initializes a local-port bitmap, installs `cm_create`, `cm_destroy`, `cm_connect`, `cm_abort`, `cm_close`, and `cm_select_dev` callbacks into `struct cnic_dev`, and registers the internal `CNIC_ULP_L4` handler.
- Active iSCSI connection setup goes through `cnic_cm_create()`, `cnic_cm_connect()`, route/port setup in `cnic_get_route()`, userspace path resolution through `cnic_send_nlmsg()`, path update handling in `cnic_iscsi_nl_msg_recv()`, page offload in `cnic_cm_set_pg()`, and final connect KWQE generation in `cnic_cm_conn_req()`.
- Close and abort handling use state-machine helpers. `cnic_cm_close()` and `cnic_cm_abort()` prepare flags, submit close/reset KWQEs when a connection is offloaded, or delegate to the chip-specific `close_conn` callback. BNX2 completes directly in `cnic_close_bnx2_conn()`, while BNX2X can sequence searcher delete and terminate-offload ramrods in `cnic_close_bnx2x_conn()`.
- Delayed delete work is centralized in `cnic_delete_task()`. It handles `CNIC_CTL_STOP_ISCSI_CMD`, waits for BNX2X delete grace periods, submits common CFC deletes, frees per-connection resources, decrements iSCSI connection counts, and reschedules when a context is not old enough to delete.

## Dependencies

- Linux kernel infrastructure: modules, netdevice notifiers, `rtnl_lock`, RCU, mutexes, spinlocks, workqueues, delayed work, wait queues, PCI references, DMA coherent allocation, IRQ registration, UIO, VLAN helpers, routing helpers, IPv6 helpers, random numbers, memory barriers, and ethtool driver info.
- CNIC public and private contracts from `cnic_if.h`, `cnic.h`, and `cnic_defs.h`; these provide `struct cnic_dev`, `struct cnic_sock`, ULP operation tables, control commands, flag definitions, queue element formats, and register helpers/macros.
- Hardware-specific contracts from `bnx2.h`, `bnx2x/bnx2x.h`, `bnx2x_reg.h`, `bnx2x_fw_defs.h`, and `bnx2x_hsi.h`, as used through register offsets, status-block layouts, chip tests, CID encoding, and ramrod structures.
- Storage offload protocol layouts from the included bnx2i iSCSI constants/HSI headers and bnx2fc FCoE constants. This file constructs and interprets iSCSI, FCoE, L4, and L2 KWQE/KCQE payloads using those structures.
- Userspace iSCSI path communication depends on `<scsi/iscsi_if.h>` message types and path structures, but message transport is delegated to the registered iSCSI ULP through `iscsi_nl_send_msg()`.

## Integration Points

- Ethernet drivers integrate by exposing `cnic_probe()`, `drv_register_cnic()`, `drv_unregister_cnic()`, `drv_ctl()`, and, for BNX2X, `drv_submit_kwqes_16()` and `drv_get_fc_npiv_tbl()` through `struct cnic_eth_dev`.
- ULP drivers integrate through `cnic_register_driver()` and per-device `register_device()`. The CNIC core calls ULP hooks such as `cnic_init`, `cnic_exit`, `cnic_start`, `cnic_stop`, `indicate_kcqes`, `indicate_netevent`, `cm_*` completion callbacks, `iscsi_nl_send_msg`, and `cnic_get_stats`.
- UIO integration exposes register space, status blocks, L2 rings, and packet buffers under `bnx2_cnic` or `bnx2x_cnic`. `cnic_uio_open()` requires `CAP_NET_ADMIN`, resets rings on open, and keeps `udev->uio_dev` as the ownership marker.
- Netdevice events are forwarded to ULPs through `cnic_rcv_netevent()`. VLAN device events are remapped to the real device with a nonzero VLAN marker so ULPs can react to VLAN-specific changes.
- Hardware control integrates through `drv_ctl()` commands for context writes, indirect register access, L2 ring start/stop, SPQ credit returns, ULP register/unregister notifications, and iSCSI stopped notifications.
- FCoE-specific integration is limited to BNX2X E2-plus support. The file allocates a second KCQ, gates FCoE KWQEs with `CNIC_SUPPORTS_FCOE()`, and exposes NPIV table retrieval through `get_fc_npiv_tbl`.

## Risks

- Refcount and RCU ordering are critical. ULP tables are updated under `cnic_lock`, read under RCU, and paired with wait loops on `ULP_F_CALL_PENDING`; missed synchronization can call into unloaded ULP code or leak device references.
- Startup and teardown cross several owners: netdevice notifier, Ethernet driver callbacks, UIO open state, workqueues, IRQs, PCI references, ULP callbacks, and connection-manager state. Changing the order can produce stale interrupts, dangling UIO mappings, or resources freed while completions are still being processed.
- BNX2 and BNX2X queue formats differ. Index wrapping, page-table endianness, next-page descriptors, status block layouts, and doorbell semantics are all hardware-specific, so sharing helpers across both paths is easy to get subtly wrong.
- Connection close on BNX2X is asynchronous and multi-stage. `CTX_FL_DELETE_WAIT`, `CTX_FL_OFFLD_START`, `ctx->timestamp`, wait queues, and delayed work must stay consistent or CIDs may be freed too early, never freed, or reported as still offloaded.
- The route/path-resolution flow depends on both kernel routing and userspace iSCSI path updates. Invalid MAC resolution, VLAN mismatch, UIO absence, or ULP absence can convert connection setup into delayed upcalls rather than immediate errno.
- Several waits are bounded polling loops (`msleep`, `udelay`, status-index checks). Timeout paths log warnings/errors but may continue cleanup, so tests need to inspect logs and device state rather than only syscall return values.
- Many hardware writes rely on register and memory-layout macros defined outside this file. Any mismatch between firmware/HSI structure size and the assumed `CNIC_KWQ16_DATA_SIZE` payloads can break ramrod setup; the code contains explicit size checks for several BNX2X parameter blocks.

## Test/Build Signals

- Build signal: successful compilation of `cnic.c` requires the CNIC interface headers, BNX2/BNX2X hardware headers, bnx2i/bnx2fc protocol headers, UIO, netdevice, routing, and DMA APIs to agree on all structures and macros used here.
- Module signal: loading should print the `QLogic cnic Driver` version string, register `cnic_netdev_notifier`, and create `cnic_wq`; unloading should unregister the notifier, release UIO devices, and destroy the workqueue.
- Device discovery signal: registering a `bnx2` or `bnx2x` netdevice with a working `cnic_probe()` should log `Added CNIC device`; unregistering should remove it from `cnic_dev_list` and log `Removed CNIC device`.
- Runtime startup signal: `NETDEV_UP` should call the Ethernet driver's CNIC registration hook, allocate resources, initialize KWQ/KCQ/status blocks, open the connection manager, mark CNIC up, and call registered ULP `cnic_start()` hooks.
- Queue-processing signal: KWQE submissions should produce KCQEs routed by layer to iSCSI, FCoE, L4, or RDMA ULPs, and ramrod completions should return SPQ credits through `DRV_CTL_RET_L5_SPQ_CREDIT_CMD`.
- UIO signal: opening the UIO device as a `CAP_NET_ADMIN` process should reset L2 rings; packet ring consumer changes should trigger `uio_event_notify()`.
- Error signals include `register_cnic failed`, `allocate resource failure`, `KCQ index not resetting to 0`, `iSCSI CLIENT_SETUP did not complete`, `iSCSI CLIENT_HALT did not complete`, `KWQE failed`, `CID ... not deleted`, and warnings about lingering iSCSI connections or ULP calls.
