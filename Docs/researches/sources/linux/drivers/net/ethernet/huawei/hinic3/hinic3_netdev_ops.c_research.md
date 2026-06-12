# Research: sources/linux/drivers/net/ethernet/huawei/hinic3/hinic3_netdev_ops.c

## Purpose
Implements Linux `net_device_ops` for opening/closing the NIC, feature changes, MTU/MAC/VLAN operations, TX timeout handling, stats aggregation, RX mode scheduling, and transmit entry point binding.

## Important APIs/Data Structures
Exports `hinic3_set_netdev_ops()` and `hinic3_set_hw_features()`. Static `hinic3_netdev_ops` binds ndo callbacks. It uses `struct hinic3_dyna_txrxq_params`, `struct hinic3_dyna_qp_params`, IRQ entries, VLAN bitmap macros, queue resources, and feature masks.

## Control Flow
Open initializes NIC IO resources, sets up active queue count and MSI-X entries, allocates QP/TX/RX resources, initializes QPs, opens the channel by programming contexts, IRQs, RSS/configuration, then enables vport/port and starts TX queues. Close disables vport/port, closes channel, uninitializes QPs, and frees channel resources. Feature changes call specialized firmware wrappers for LRO, RX VLAN stripping, and VLAN filtering. MAC/MTU/VLAN operations call NIC config commands. Stats aggregate per-queue counters under u64 sync.

## Dependencies
Depends on netdevice/vxlan/vlan helpers, HWIF ID helpers, NIC config firmware APIs, NIC IO allocation/configuration APIs, RSS, RX, and TX modules.

## Integration Points
Installed by `hinic3_main.c` during probe. IRQ setup is delegated to `hinic3_irq.c`; RX mode work to `hinic3_filter.c`; feature defaults are initialized by `hinic3_main.c`; TX start uses `hinic3_xmit_frame()`.

## Risks
Resource lifetimes span several modules and require symmetric open/close cleanup. The close path declares a local `struct hinic3_dyna_qp_params qp_params` without reconstructing fields before passing it to uninit/free helpers, which is a code-reading risk unless those helpers ignore the contents or fill it internally. VLAN bitmap indexing assumes `vlan_bitmap` is sized for all VLAN IDs.

## Test/Build Signals
Exercise `ip link set up/down`, MTU changes, MAC changes, VLAN add/delete, feature toggles, VXLAN offload checks, TX timeout, and stats reads. Static/build review should confirm the close-path QP parameter contract.
