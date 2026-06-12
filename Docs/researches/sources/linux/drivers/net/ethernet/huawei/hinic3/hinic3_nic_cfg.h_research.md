# Research: sources/linux/drivers/net/ethernet/huawei/hinic3/hinic3_nic_cfg.h

## Purpose
Declares the NIC configuration API and NIC-facing representations for MTU limits, VLAN masks, link modes, port/module events, port info, pause config, and cached NIC configuration.

## Important APIs/Data Structures
Defines MTU and VLAN constants, NIC event types, `struct hinic3_sq_attr`, link mode enums, port enable command state bits, wire types, XSFP structs, module event enums, `struct hinic3_nic_port_info`, `struct hinic3_nic_pause_config`, and `struct hinic3_nic_cfg`. Public APIs wrap firmware commands for features, LRO, VLAN offload/filter, function table, MTU, MAC, CI table, QP flush, force drop, RX mode, DCB, port/vport, VLAN, link, port info, and pause info.

## Control Flow
The header is a declaration layer. NIC lifecycle code calls these APIs during probe, open/close, ndo operations, ethtool requests, and RX mode work.

## Dependencies
Includes HWIF identity helpers, common management ABI, and L2NIC/HILINK interface definitions. Forward-declares `hinic3_hwdev` and `hinic3_nic_dev`.

## Integration Points
Used by `hinic3_main.c`, `hinic3_netdev_ops.c`, `hinic3_filter.c`, `hinic3_ethtool.c`, and `hinic3_nic_cfg.c`.

## Risks
Enums and structs mirror firmware-visible values; changing them without firmware coordination breaks commands and ethtool mapping. `HINIC3_VLAN_ID_MASK` includes more bits than the Linux VLAN ID range, so callers also validate against `VLAN_N_VID`.

## Test/Build Signals
Build validates prototypes and enum names. Runtime signals include successful MAC/VLAN/MTU/link/pause commands and ethtool link mode output.
