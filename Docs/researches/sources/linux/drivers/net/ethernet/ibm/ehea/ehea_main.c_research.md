# Research: sources/linux/drivers/net/ethernet/ibm/ehea/ehea_main.c

## Purpose

This is the main IBM eHEA Ethernet driver implementation. It owns module initialization, IBM eBus probing, adapter and logical-port setup, netdev operations, NAPI/IRQ handling, TX/RX data paths, link/event processing, multicast/VLAN programming, reset handling, memory hotplug handling, crash cleanup, and sysfs controls for dynamic port add/remove.

## Important APIs/Data Structures

- Module parameters `msg_level`, `rq1_entries`, `rq2_entries`, `rq3_entries`, `sq_entries`, `use_mcs`, and `prop_carrier_state` tune logging, queue sizes, queue count, and carrier behavior.
- Global state includes `adapter_list`, `ehea_driver_flags`, `dlpar_mem_lock`, `ehea_fw_handles`, and `ehea_bcmc_regs`.
- `ehea_driver` is the `platform_driver` registered on IBM eBus with OF matches for eHEA adapters and logical ports.
- `ehea_netdev_ops` wires netdev operations to open/stop, TX, stats, MAC address, RX mode, VLAN add/remove, and TX timeout paths.
- Core exported-to-driver helpers from this file are `ehea_sense_port_attr` and `ehea_set_portspeed`, used by ethtool and link-event paths.

## Control Flow

Module load validates parameters, registers the IBM eBus driver, and creates a driver `capabilities` sysfs attribute. Adapter probe registers memory/crash hooks on the first adapter, reads the adapter handle, senses adapter attributes, creates a notification EQ, creates probe/remove-port sysfs files, discovers logical ports, requests the NEQ IRQ, and schedules initial event handling. Each port setup allocates a multiqueue netdev, senses port attributes, registers a logical port device, assigns netdev/ethtool operations and feature flags, initializes work items and wait queues, then registers the netdev.

Opening a netdev calls `ehea_up`: create per-port resources, configure default QPs, register interrupts, activate and fill QPs, register broadcast receive, mark the port up, and refresh crash-cleanup tracking. NAPI polling drains send completions, processes receive completions from RQ1/RQ2/RQ3, submits GRO packets, refills receive queues, acknowledges CQ entries, and re-arms CQ events. TX maps each SKB to a port resource by queue mapping, builds either immediate-data or descriptor SWQEs, handles VLAN insertion and checksumming/TSO setup, posts the WQE, and stops the TX queue when SWQEs are low.

## Dependencies

The file depends on the eHEA internal headers for shared structs, MMIO helpers, hypervisor calls, and queue/memory APIs. It also depends on Linux netdev, NAPI, VLAN, SKB, workqueue, tasklet, notifier, memory-hotplug, crash-shutdown, OF, and IBM eBus APIs. Runtime operation depends on eHEA firmware hypervisor calls succeeding.

## Integration Points

`ehea_ethtool.c` calls this file's port sensing and speed-setting functions. `ehea_qmr.c` provides QP/CQ/EQ creation, memory-region registration, and bus-map maintenance used during probe, open, reset, and memory hotplug. `ehea_phyp.c` provides the hypervisor calls used for port attributes, BCMC registration, QP state changes, event reset, and adapter queries. The netdev core invokes this file through `ehea_netdev_ops`, while sysfs invokes dynamic `probe_port` and `remove_port` handlers.

## Risks

The file coordinates many asynchronous contexts: IRQs, NAPI, tasklets, reset work, delayed stats work, memory notifiers, reboot notifiers, and crash handlers. Queue stop/restart and `__EHEA_STOP_XFER` handling are sensitive during memory hotplug and MR re-registration. Error unwinds in probe/open/resource setup must keep firmware handles, interrupts, SKBs, and netdev state synchronized. Port resets triggered by bad CQE/AER status can race with user-driven stop/remove paths, so the port lock and disable flags are important.

## Test/Build Signals

Build signals are successful linking of the composite eHEA module with netdev, IBM eBus, notifier, and hypervisor symbols. Runtime signals include module load logging the driver release, adapter probe on matching OF nodes, netdev registration, successful `ip link set up`, interrupts firing for receive/send/NEQ, `ethtool -S` counters moving, VLAN and multicast programming succeeding, memory online/offline notifier paths completing, and module unload freeing resources without firmware-handle leaks.
