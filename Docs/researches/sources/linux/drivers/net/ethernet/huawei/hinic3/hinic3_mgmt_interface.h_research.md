# Research: sources/linux/drivers/net/ethernet/huawei/hinic3/hinic3_mgmt_interface.h

## Purpose
Defines the L2NIC and HILINK management command ABI used by NIC feature negotiation, MAC/VLAN programming, queue attributes, RX mode, RSS, pause, DCB, port enable, link status, and port information.

## Important APIs/Data Structures
Important command structs include `l2nic_cmd_feature_nego`, `l2nic_cmd_set_func_tbl`, MAC set/update/delete payloads, VLAN config/offload/filter payloads, `l2nic_cmd_set_ci_attr`, queue resource clear, force packet drop, vport state, RX mode, DCB, LRO config/timer, pause config, RSS context/key/config payloads, and HILINK port/link structs. Enums define L2NIC command IDs, ucode commands, MAG commands, NIC feature bits, and service type values.

## Control Flow
No runtime logic exists. `hinic3_nic_cfg.c` fills these structs, sends them with `hinic3_send_mbox_to_mgmt()` using the proper management module, and inspects embedded message status.

## Dependencies
Depends on Linux bitfield/bits/types, Ethernet address length, and common management header definitions from `hinic3_hw_intf.h`.

## Integration Points
`hinic3_nic_cfg.c` is the primary consumer. `hinic3_ethtool.c` depends on link mode and wire type enums. `hinic3_filter.c` depends on RX mode bit definitions. RSS code outside this subset likely consumes RSS constants and structs.

## Risks
Feature bit masks and command IDs are firmware ABI. `HINIC3_NIC_F_ALL_MASK` and default feature masks must align with capabilities reported by firmware and with netdev feature setup. RSS table/key sizes are fixed and must match hardware expectations.

## Test/Build Signals
Successful NIC probe and ethtool link reporting validate a broad part of this ABI. MAC/VLAN/RSS/LRO/pause tests exercise individual command structures.
