# Research: sources/linux/drivers/net/ethernet/pensando/ionic/ionic_lif.c

## Purpose

`ionic_lif.c` is the main logical-interface implementation for the Ionic netdev. It allocates and initializes the LIF, AdminQ/NotifyQ, TX/RX QCQs, interrupts, RSS state, RX filters, XDP state, hardware timestamp queues, netdevice operations, VF controls, queue reconfiguration, and firmware reset recovery.

## Important APIs/Data Structures

- Public lifecycle APIs: `ionic_lif_alloc()`, `ionic_lif_init()`, `ionic_lif_register()`, `ionic_lif_unregister()`, `ionic_lif_deinit()`, `ionic_lif_free()`, `ionic_restart_lif()`, `ionic_lif_identify()`, and `ionic_lif_size()`.
- Queue/QCQ helpers: `ionic_qcq_alloc()`, `ionic_qcq_enable()`, `ionic_qcq_disable()`, `ionic_txrx_alloc()`, `ionic_txrx_init()`, `ionic_txrx_enable()`, `ionic_txrx_deinit()`, `ionic_txrx_free()`, and `ionic_reconfigure_queues()`.
- Interrupt helpers: `ionic_intr_alloc()`, `ionic_intr_free()`, `ionic_alloc_qcq_interrupt()`, `ionic_isr()`, and affinity notifier callbacks.
- Netdev operations are collected in `ionic_netdev_ops`, including open/stop, xmit via `ionic_start_xmit`, stats, RX mode, feature change, MAC change, MTU change, VLAN hooks, VF hooks, XDP hooks, and hardware timestamp hooks.
- Deferred work uses `struct ionic_deferred_work` types for RX mode sync, link status checks, and LIF reset transitions.
- HW timestamp queue APIs: `ionic_lif_create_hwstamp_txq()`, `ionic_lif_create_hwstamp_rxq()`, `ionic_lif_config_hwstamp_rxq_all()`, `ionic_lif_set_hwstamp_txmode()`, and `ionic_lif_set_hwstamp_rxfilt()`.

## Control Flow

Allocation begins in `ionic_lif_alloc()`: allocate identity/netdev/LIF state, identify the LIF, size MTU and queues, initialize locks/work, allocate DMA LIF info, affinity masks, AdminQ/NotifyQ structures, RSS table, and optional PHC state. `ionic_lif_init()` then sends a LIF init device command, maps the kernel doorbell page, initializes AdminQ and NotifyQ, negotiates NIC features, initializes RX filters, sets the station MAC, and marks the LIF initialized.

Open/close flow is netdev-driven. `ionic_open()` allocates TX/RX queues, initializes them via AdminQ queue init commands, sets real queue counts, starts queues only when carrier is up, and recreates timestamp queues if needed. `ionic_stop()` stops queues, deinitializes them, and frees queue memory unless firmware reset handling is already in progress.

Link and firmware events are decoupled through deferred work. NotifyQ service schedules link checks or LIF reset work; link-up starts queues and carrier, link-down stops queues. Firmware-down detaches the netdev, unregisters aux devices, stops/frees queues, deinitializes the LIF, resets the device, and frees QCQs. Firmware-up re-identifies the device and port, reinitializes the LIF, replays VF/RX-filter state, restores TX/RX queues, reattaches the netdev, and asks `ionic_phc.c` to replay timestamp settings.

Queue reconfiguration supports descriptor count, queue count, interrupt split, XDP, RX feature, and CMB changes. Non-CMB reconfiguration allocates replacement rings, stops queues, swaps ring internals while preserving interrupt ownership where possible, reallocates interrupts if the layout changes, restarts queues, and frees old storage. CMB reconfiguration frees first because on-device memory is limited.

## Dependencies

This file depends heavily on the Linux networking, NAPI, IRQ, DMA, page-pool, XDP, VLAN, PCI, cpumask, and workqueue APIs. Internal dependencies include `ionic.h`, `ionic_bus.h`, `ionic_dev.h`, `ionic_lif.h`, `ionic_aux.h`, `ionic_txrx.h`, `ionic_ethtool.h`, `ionic_debugfs.h`, and RX filter helpers. Device communication is routed through AdminQ helpers from `ionic_main.c` and dev-command builders in other Ionic headers.

## Integration Points

- Netdev registration exposes the LIF to the kernel networking stack through `ionic_netdev_ops`.
- AdminQ and device-command flows integrate with `ionic_main.c` for firmware communication and status handling.
- TX/RX data path functions come from `ionic_txrx.h` and are wired into NAPI callbacks and netdev xmit/XDP hooks.
- `ionic_phc.c` plugs into timestamp get/set netdev operations and relies on this file for timestamp queue/filter commands.
- RX filter, VLAN, RSS, VF, auxbus/RDMA, debugfs, CMB, and doorbell support are coordinated through the LIF state.

## Risks

- Lock ordering is delicate: `queue_lock`, `config_lock`, `adminq_lock`, deferred work, NAPI disable, and firmware reset bits interact across interrupt, workqueue, and netdev contexts.
- Firmware reset recovery intentionally skips some AdminQ commands after communication errors; missing that behavior can hang teardown.
- Queue reconfiguration swaps live queue internals and reallocates interrupts; stale NAPI, page-pool, debugfs, XDP RXQ info, or interrupt references are high-risk.
- HW timestamp queues use reserved queue slots and shared AdminQ interrupts, so normal queue sizing must preserve those resources.
- RX mode/filter overflow forces promiscuous/all-multicast behavior; incorrect counts can either drop traffic or overexpose traffic.
- XDP constraints depend on MTU, split interrupts, page-pool memory model, and frag support.

## Test/Build Signals

- Build signals include successful compilation with PTP, XDP, page_pool, VLAN, SR-IOV, and debugfs configurations.
- Probe/open tests should verify LIF identify/init, AdminQ/NotifyQ init, queue allocation/init/enable, carrier transitions, and clean stop/free.
- Runtime validation should cover link change events, firmware down/up recovery, queue reconfiguration via ethtool, XDP attach/detach, MTU changes, VLAN add/del, MAC changes, RSS config, VF operations, and hardware timestamp enablement.
- Watch for logs such as queue init/enable failures, AdminQ timeouts, missing interrupts, CMB allocation failures, RX filter sync failures, and "FW Up/Down" recovery messages.
