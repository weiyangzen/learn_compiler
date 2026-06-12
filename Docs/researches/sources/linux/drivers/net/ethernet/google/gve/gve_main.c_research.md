# Research: sources/linux/drivers/net/ethernet/google/gve/gve_main.c

## Purpose

This is the central PCI/netdevice lifecycle file for the GVE driver. It probes and removes the PCI device, initializes private state and admin queue resources, selects GQI vs DQO datapaths, allocates notification blocks and queue memory, starts/stops queues, handles resets and service work, manages XDP/AF_XDP integration, supports runtime queue operations, and wires netdevice, queue-management, stat, and PCI driver operation tables.

## Important APIs and Data Structures

- Driver identity: `gve_driver_name`, `gve_version_str`, and PCI `gve_driver`.
- Netdevice operations: `gve_netdev_ops` with start-xmit, open/stop, stats, timeout, feature, BPF/XDP, XSK wakeup, and hardware timestamp config hooks.
- Queue management/stat ops: `gve_queue_mgmt_ops` and `gve_stat_ops`.
- NAPI handlers: `gve_napi_poll` for GQI and `gve_napi_poll_dqo` for DQO.
- Resource setup/teardown: `gve_setup_device_resources`, `gve_teardown_device_resources`, `gve_init_priv`, `gve_teardown_priv_resources`.
- Queue lifecycle: `gve_queues_mem_alloc`, `gve_queues_start`, `gve_queues_stop`, `gve_queues_mem_remove`, `gve_open`, `gve_close`.
- Reconfiguration: `gve_adjust_config`, `gve_adjust_queues`, RX buffer length/header-split helpers.
- Reset flow: `gve_schedule_reset`, `gve_reset`, `gve_reset_and_teardown`, `gve_reset_recovery`.
- XDP/XSK support: `gve_xdp`, `gve_set_xdp`, `gve_xsk_pool_enable`, `gve_xsk_pool_disable`, `gve_reg_xdp_info`.

## Control Flow

Probe enables the PCI device, requests BARs, maps register and doorbell windows, writes the driver version, reads max queues, allocates the netdevice, sets operation tables and feature bits, creates the workqueue, and calls `gve_init_priv`. Private initialization allocates the admin queue, verifies compatibility, describes the device unless skipped, derives queue counts from MSI-X vectors, initializes DQO defaults and timestamp config, allocates XSK bitmap state, sets XDP feature flags, and configures device resources.

Opening the interface builds current TX/RX allocation configs, allocates ring memory for the selected format, starts queues, registers QPLs if needed, creates device queues through the admin queue, posts RX buffers, enables NAPI/interrupts, starts stats reporting, and schedules service work. Closing reverses this: carrier off, turndown, page-cache drain, admin queue destroy, QPL unregister, stats timer stop, XDP info unregister, ring stop, then memory removal by the caller.

Interrupts schedule either management work or NAPI. GQI NAPI masks/acks legacy IRQ doorbells and explicitly checks pending TX/RX work before rearming. DQO NAPI polls DQO TX/RX/XDP/XSK paths and re-enables interrupts through the DQO ITR doorbell, with a CPU-affinity check before returning full budget.

Reset handling clears reset flags, tears down queues/resources, reinitializes private resources with `skip_describe_device`, and reopens if the interface was up. Service work reads device status, handles reset/report-stats requests, and updates link carrier state.

## Dependencies

The file includes Linux PCI, interrupt, BPF, timer, workqueue, queue, and XDP headers plus `gve.h`, `gve_dqo.h`, `gve_adminq.h`, `gve_register.h`, and `gve_utils.h`. It depends heavily on admin queue functions for describe/configure/create/destroy/reset/report operations and on datapath files for GQI/DQO TX/RX hooks.

## Integration Points

`gve_ethtool.c` calls reconfiguration, reset, RSS, header-split, and RX-buffer helpers defined here. `gve_rx.c`, `gve_rx_dqo.c`, and `gve_tx.c` provide queue-specific operations invoked through GQI/DQO branches. `gve_ptp.c` is initialized when NIC timestamps are supported. `gve_flow_rule.c` is integrated through cache allocation, reset, and ethtool dispatch. `gve_register.h` defines the BAR register layout and status bits used by probe and service work.

## Risks

This file coordinates many partially ordered resources; error paths must free exactly the resources already acquired. GQI and DQO branching must stay consistent across allocation, start, stop, free, NAPI, XDP, and stats. XDP imposes strict queue symmetry and MTU/buffer constraints; violating them breaks RX-to-XDP-TX mapping. Reset paths run under rtnl/netdev locks and must avoid double frees, especially in single-queue management failure paths. DQO timestamp and header-split features interact with XDP and queue format checks. MSI-X vector reduction changes max and active queue counts and must remain synchronized with notification block mapping.

## Test and Build Signals

Build signals include successful registration of netdevice, ethtool, queue-management, stat, and PCI operation tables. Runtime tests should cover probe/remove, open/close, suspend/resume, reset requested by device and userspace, GQI and DQO formats, QPL and raw addressing, queue count changes, ring changes, XDP attach/detach, AF_XDP pool enable/disable, ntuple reset on feature disable, stats reporting, hardware timestamp configuration, TX timeout queue kick/reset, and single RX queue start/stop operations.
