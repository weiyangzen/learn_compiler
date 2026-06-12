# Research: sources/linux/drivers/net/ethernet/huawei/hinic/hinic_main.c

## Purpose
`hinic_main.c` is the Linux PCI/netdev entry point for the HiNIC driver. It registers the PCI driver, creates and registers `net_device` instances, manages open/close lifecycle, wires Tx/Rx queue objects to hardware QPs, handles link events, configures RSS and feature offloads, and exposes PF SR-IOV netdev operations.

## Important APIs/Data Structures
Important entry points include `hinic_open`, `hinic_close`, `hinic_probe`, `hinic_remove`, and module init/exit. Static helpers create/free Tx/Rx queues, initialize RSS, update MAC/VLAN filters, process link/cable/error events, and configure features through `set_features`. It uses `struct hinic_dev`, `struct hinic_txq`, `struct hinic_rxq`, `struct hinic_rx_mode_work`, `struct hinic_intr_coal_info`, Linux `net_device_ops`, PCI IDs, module parameters `tx_weight` and `rx_weight`, and flags such as `HINIC_INTF_UP`, `HINIC_LINK_UP`, and `HINIC_RSS_ENABLE`.

## Control Flow
Probe enables PCI resources, sets a 64-bit DMA mask, initializes hardware, allocates a multiqueue Ethernet device, reads/adds the MAC, configures MTU/features/PFC, registers management callbacks, initializes debug and interrupt coalescing state, then registers the netdev. Open brings hardware interface up, creates Tx queues, enables Tx NAPI, creates Rx queues, enables RSS, programs max queue count, enables port/function state, reads link state, and wakes carrier/queues if link is up. Close reverses this by disabling NAPI/carrier/queues, disabling port state, tearing down RSS, freeing queues, and bringing hardware down. Remove unregisters the netdev, disables SR-IOV for PFs, unregisters callbacks, destroys workqueues, and frees hardware/devlink resources.

## Dependencies
It depends on Linux PCI, netdevice, VLAN, workqueue, bitmap, devlink, and module APIs. Internal dependencies include debugfs, hardware QP/device, devlink, port, Tx, Rx, device-private, and SR-IOV headers.

## Integration Points
This file coordinates nearly every listed hinic component: queue creation calls `hinic_init_txq` and `hinic_init_rxq`; feature changes call `hinic_port_*`; SR-IOV ops are installed for PF netdevs; mailbox link events notify VFs; ethtool hooks are installed through `hinic_set_ethtool_ops`.

## Risks
Lifecycle ordering is critical. Queue teardown must mirror setup, RSS template allocation must be freed only when enabled, and management callbacks/work items must be canceled before hardware teardown. Feature rollback partially restores `netdev->features` on failures. SR-IOV disable waits can delay removal, and assigned VFs prevent full deallocation. MAC/VLAN update paths are serialized by `mgmt_lock`.

## Test/Build Signals
Build signals include successful module compilation and PCI ID registration. Runtime signals include probe/remove success, `ip link set up/down`, MAC/MTU/VLAN changes, RSS queue counts, feature toggles, link event handling, interrupt coalescing setup, Tx timeout diagnostics, and PF/VF operation validation.
