# Research: sources/linux/drivers/net/ethernet/huawei/hinic3/hinic3_nic_cfg.c

## Purpose
Wraps L2NIC and HILINK firmware commands for NIC feature negotiation, LRO/VLAN/MAC/CI/RX-mode configuration, queue resource flush, port/vport state, DCB, link/port info, and pause information.

## Important APIs/Data Structures
Exports all APIs declared in `hinic3_nic_cfg.h`, including feature get/set/test/update, LRO state, VLAN offload/filter, function table/MTU, MAC get/set/delete/update, CI table, QP flush, force TX drop, RX mode, VLAN add/delete, port enable, DCB sync, link status, port info, vport enable, and pause query. It uses command structs from `hinic3_mgmt_interface.h`.

## Control Flow
Most functions build a command payload with function ID or port ID, initialize default mailbox params, send to management with `MGMT_MOD_L2NIC` or `MGMT_MOD_HILINK`, and translate transport/status errors. MAC helpers validate VLAN IDs and handle VF-specific "PF already set VF MAC" status. LRO state sets IPv4/IPv6 LRO and, for PFs, LRO timer. Port enable is skipped for VFs.

## Dependencies
Depends on mailbox transport, HWIF PF/VF/function/port helpers, NIC device/IO state, VLAN constants, Ethernet address helpers, and L2NIC/HILINK ABI structs.

## Integration Points
Called by `hinic3_main.c` during software init and feature programming, by `hinic3_netdev_ops.c` for open/close and ndo operations, by `hinic3_filter.c` for MAC/RX mode sync, and by `hinic3_ethtool.c` for link and pause queries.

## Risks
Error translation is inconsistent by command and can collapse firmware status details. MAC status handling intentionally treats duplicate MAC and PF-configured VF MAC specially. Commands require initialized mailbox and valid `chip_present_flag`; teardown paths must avoid calls after API stop.

## Test/Build Signals
Probe exercises feature negotiation, default MAC, function table, and feature programming. Netdev operations exercise MTU, MAC, VLAN, LRO, VLAN offload/filter, vport/port, link, and pause commands.
