# Research: sources/linux/drivers/net/ethernet/qlogic/qede/qede_main.c

## Purpose

`qede_main.c` is the central QEDE PCI/netdev driver implementation for QLogic/Marvell FastLinQ 4xxxx Ethernet devices. It registers the PCI driver, acquires the QED Ethernet operations table, allocates and initializes `net_device` state, handles probe/remove/shutdown, manages load/unload/reload, configures queues, interrupts, NAPI, link state, SR-IOV PF operations, traffic-class offload, stats, periodic work, recovery, hardware-error handling, devlink reporting, and QED management TLV callbacks.

## Important APIs and Data Structures

- Module and PCI APIs: `qede_init()`, `qede_cleanup()`, `qede_probe()`, `qede_remove()`, `qede_shutdown()`, `qede_io_error_detected()`, `qede_pci_driver`, `qede_pci_tbl`, and `qede_err_handler`.
- Netdev APIs: `qede_open()`, `qede_close()`, `qede_get_stats64()`, `qede_tx_timeout()`, `qede_setup_tc_offload()`, and `qede_netdev_ops`/VF variants.
- Device allocation/init APIs: `qede_alloc_etherdev()`, `qede_init_ndev()`, `qede_config_debug()`, `qede_alloc_fp_array()`, `qede_init_fp()`, and `qede_set_real_num_queues()`.
- Load/unload APIs: `qede_load()`, `qede_unload()`, `qede_reload()`, `qede_set_num_queues()`, memory allocation/free helpers for status blocks, RX queues, TX queues, fast paths, IRQ setup, and queue start/stop helpers.
- Recovery/error APIs: `qede_sp_task()`, `qede_schedule_recovery_handler()`, `qede_recovery_handler()`, `qede_recovery_failed()`, `qede_schedule_hw_err_handler()`, `qede_generic_hw_err_handler()`, and `qede_atomic_hw_err_handler()`.
- Important structures are `struct qede_dev`, `struct qed_dev_eth_info`, `struct qed_probe_params`, `struct qed_slowpath_params`, `struct qede_fastpath`, `struct qede_rx_queue`, `struct qede_tx_queue`, `struct qed_update_vport_params`, `struct qed_start_vport_params`, `struct qed_queue_start_common_params`, `struct qed_{rxq,txq}_start_ret_params`, and QED operation tables.

## Control Flow

Module initialization calls `qede_forced_speed_maps_init()`, obtains QED Ethernet ops with `qed_get_eth_ops()`, registers a netdevice notifier, and registers the PCI driver. PCI probe converts the PCI ID private data into PF/VF mode and calls `__qede_probe()`.

`__qede_probe()` calls QED common probe for `QED_PROTOCOL_ETH`, updates PF resource parameters, starts QED slowpath, queries device Ethernet info, allocates or reuses a `net_device` depending on normal versus recovery probe, registers devlink on normal probe, initializes netdev features and operations, attaches RDMA integration, initializes work/locks/periodic stats, registers the netdev, sets the QED-visible interface name, enables PTP for PFs, registers QED callbacks, installs DCB ops when configured, and schedules stats collection when configured.

Open and close are standard netdev lifecycle hooks. `qede_open()` powers the device to D0, calls `qede_load()`, resets UDP tunnel offload notifications, and tells QED the driver is active. `qede_close()` calls `qede_unload()` and marks driver state inactive in QED.

`qede_load()` requests fast-path interrupt resources, allocates the fast-path array, initializes RX/TX/XDP queue metadata, allocates status blocks and rings, sets real netdev queue counts, allocates aRFS state when supported, adds/enables NAPI, requests MSI-X or SIMD interrupt handlers, starts the vport/RX/TX/XDP queues, configures traffic classes, restores VLAN filters, requests link up, sets the internal state open, and applies per-queue coalescing. Error unwind reverses each stage in order.

`qede_start_queues()` starts the firmware vport, then for every fast path starts RX queues, XDP TX queues, and per-TC TX queues. RX queues get producer addresses and initial producer updates. TX queues get doorbell addresses, firmware handles, hardware consumer pointers, and doorbell recovery registration. After queues are started, vport update activates the vport, enables TX switching when needed, and configures RSS.

`qede_unload()` clears the link request, closes RDMA, disables OS TX, optionally sets link down and stops firmware queues, marks VLANs nonconfigured, stops QED fastpath, tears down aRFS, frees IRQs, disables queue interrupts, removes NAPI, empties TX queues during recovery, frees all fast-path memory, and clears PTP TX skip stats. Normal unload sets state closed; recovery unload preserves enough state to reload.

Deferred work is centralized in `qede_sp_task()`. It handles recovery under RTNL and the QEDE lock, RX mode reconfiguration, aRFS filter processing, generic hardware error handling, and PCI AER recovery processing. `qede_recovery_handler()` moves the driver to recovery state, runs QED recovery prolog, unloads if open, removes the QED device in recovery mode, reprobes it, reloads if it had been open, restores RX mode/tunnel notifications, and restores the previous state or detaches the device on failure.

## Dependencies

- QED core and Ethernet ops: common probe/remove/slowpath/devlink/power/state/SB/interrupt/chain/doorbell/recovery APIs, Ethernet vport and queue start/stop/update APIs, stats and device-info APIs, SR-IOV APIs, PTP ops, and management TLV callbacks.
- Linux PCI, netdevice, DMA, interrupt, NAPI, workqueue, rtnetlink, ethtool, TC flower/mqprio, devlink, XDP, VLAN, UDP tunnel, and optional aRFS/SR-IOV/DCB subsystems.
- Other QEDE files provide fast-path operations (`qede_fp.c`), PTP support (`qede_ptp.c`/`.h`), RDMA integration (`qede_rdma.c`), ethtool/config/RSS/VLAN/RX mode/TC flower/aRFS helpers declared in `qede.h` or built elsewhere in the driver.

## Integration Points

- Netdev integration is through `qede_netdev_ops`, VF variants, ethtool ops setup, notifier handling for name/address changes, and traffic class offload callbacks.
- QED integration is through `qed_ops`, `qede_ll_ops`, QED common callbacks for link updates, recovery, hardware errors, and management TLVs.
- Fast path integration happens when this file allocates rings/status blocks, registers `qede_poll()`, requests `qede_msix_fp_int()`, starts QED queues, and wires `qede_start_xmit()`/XDP helpers into netdev ops.
- RDMA integration is called during probe/remove, link up/down, address change, and unload via `qede_rdma_*()`.
- PTP integration is enabled only for PFs during probe and is disabled during remove; vport start uses `handle_ptp_pkts` when `edev->ptp` exists.
- Recovery integrates with PCI AER, QED recovery callbacks, devlink fatal-error reporting, and driver workqueue state bits.

## Risks

- Probe/remove and recovery share paths with mode-specific behavior; incorrectly freeing `net_device`, devlink, or QED `cdev` during recovery can leave dangling references.
- Load/unload ordering is critical: NAPI, IRQs, firmware queues, doorbell recovery, fastpath memory, QED fastpath stop, and queue draining must remain paired.
- `qede_sp_task()` mixes RTNL locking and internal locking; adding flows without respecting the documented lock split can deadlock with SR-IOV, recovery, or netdev operations.
- Queue-count calculations combine requested RX/TX, RSS, traffic classes, XDP queues, hardware functions, and QED interrupt allocation. Mismatches cause IRQ or netdev queue setup failures.
- Hardware error handling uses bit flags to coalesce recovery and reporting. Missing flag clears can suppress future recovery or duplicate error work.
- SR-IOV and VF ops are conditional and have PF/VF behavior differences, especially PTP unsupported on VFs and PF-managed VF recovery.

## Test and Build Signals

- Build coverage requires QEDE, QED Ethernet ops, and optional configurations for `CONFIG_QED_SRIOV`, `CONFIG_RFS_ACCEL`, and `CONFIG_DCB` to exercise conditional branches.
- Probe signals include successful PCI registration, QED slowpath start, netdev registration, devlink registration, PTP enable on PFs, and log output from `qede_log_probe()`.
- Open/load signals include real RX/TX queue count setup, NAPI enable, IRQ allocation, vport/RX/TX queue start, link-up callbacks, RSS setup, VLAN restoration, and traffic through all queues.
- Failure-path signals include allocation unwind, IRQ request failures, queue start/stop failures, TX timeout diagnostics, devlink fatal-error reports, AER callbacks, and successful recovery reprobe/reload.
- Runtime tests should cover PF and VF probe, interface rename/address change, open/close cycles, reloads, MTU/feature changes, SR-IOV configuration, TC mqprio/flower offload, PTP enable/disable, RDMA notifier activity, and PCI recovery paths where practical.
