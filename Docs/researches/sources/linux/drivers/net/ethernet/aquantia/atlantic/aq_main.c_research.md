# Research: sources/linux/drivers/net/ethernet/aquantia/atlantic/aq_main.c

## Purpose
Provides the main Linux netdev front end for the Atlantic AQtion driver. It allocates netdevs, binds netdev and ethtool operations, owns open/close/start_xmit/configuration callbacks, manages XDP setup, exposes hardware timestamp hooks, and registers the PCI driver module.

## Important APIs/Data Structures
Public functions include `aq_ndev_schedule_work`, `aq_ndev_alloc`, `aq_ndev_open`, and `aq_ndev_close`. It exports static key `aq_xdp_locking_key` for XDP synchronization decisions. `aq_ndev_ops` wires netdev callbacks for open/stop, transmit, multicast, MTU, MAC address, features, VLAN add/remove, TC setup, BPF/XDP, XDP xmit, and hardware timestamp get/set. A single-thread workqueue `aq_ndev_wq` backs scheduled driver work.

## Control Flow
Module init creates the workqueue and registers the PCI function driver. `aq_ndev_alloc` creates a multiqueue Ethernet netdev with private `aq_nic_s` storage and assigns ops. Open initializes NIC state, reapplies RX filters, updates VLAN filters, and starts hardware; failure deinitializes. Close stops and deinitializes. TX sends PTP timestampable traffic through PTP xmit when active, otherwise through `aq_nic_xmit`. Feature changes clear filters, update VLAN/LRO/offload config, and restart when required. XDP attach may close/reopen the interface and toggles the static key.

## Dependencies
Depends on Atlantic NIC, PCI, ethtool, PTP, filters, hardware utilities, vector/XDP modules, Linux netdev, traffic-control, BPF, timestamping, IP/UDP parsing, and module infrastructure.

## Integration Points
Called by PCI probe code to allocate and operate netdevs. It bridges kernel networking APIs to `aq_nic_*`, `aq_filters_*`, `aq_ptp_*`, and hardware operation tables.

## Risks
Feature changes can restart a running device and must handle partial failures. PTP TX path inspects packet headers and assumes valid protocol context. XDP/LRO/MTU constraints must stay consistent with RX buffer capabilities. Workqueue creation failure prevents module load.

## Test/Build Signals
Build with PTP and XDP-related networking enabled. Runtime tests include module load/unload, PCI bind/unbind, interface up/down, MTU changes, feature toggles, VLAN operations, mqprio setup, XDP attach/detach and xmit, PTP timestamp configuration, and normal TX/RX traffic.
