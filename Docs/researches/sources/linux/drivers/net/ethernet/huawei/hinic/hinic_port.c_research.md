# Research: sources/linux/drivers/net/ethernet/huawei/hinic/hinic_port.c

## Purpose
`hinic_port.c` implements port and NIC configuration commands for the HiNIC driver. It wraps firmware/management mailbox and command queue requests for MAC, VLAN, MTU, link state, RSS, offloads, statistics, pause/PFC, link settings, loopback, LED status, and SFP EEPROM/type access.

## Important APIs/Data Structures
Public APIs include `hinic_port_add_mac`, `hinic_port_del_mac`, `hinic_port_get_mac`, `hinic_port_set_mtu`, `hinic_port_add_vlan`, `hinic_port_del_vlan`, `hinic_port_set_rx_mode`, `hinic_port_link_state`, `hinic_port_set_state`, `hinic_port_set_func_state`, `hinic_port_get_cap`, `hinic_port_set_tso`, `hinic_set_rx_csum_offload`, `hinic_set_rx_vlan_offload`, `hinic_set_vlan_fliter`, `hinic_set_max_qnum`, RSS template/table/type/hash functions, stats getters, link setting functions, pause/PFC functions, loopback, LED, and SFP helpers. Command payload structures are declared in `hinic_port.h`.

## Control Flow
Most functions construct a command structure, fill `func_idx` or `func_id` from `HINIC_HWIF_FUNC_IDX`, send it with `hinic_port_msg_cmd` or `hinic_hilink_msg_cmd`, verify error/status/output size, and return normalized Linux errors. RSS indirect and context tables use command queue buffers and split or pack payloads as firmware requires. PFC updates are protected by `nic_cfg->cfg_mutex` because pause state is derived from PFC state.

## Dependencies
The file depends on Linux netdevice, ethernet, VLAN, PCI, errno, and internal hardware interface/device, port, and device-private headers. It also depends on command queue buffer helpers for RSS table programming.

## Integration Points
`hinic_main.c` uses these APIs during probe, open, close, feature changes, VLAN/MAC operations, RSS setup, link refresh, and stats/ethtool paths. `hinic_sriov.c` uses the same port command structures for VF policy programming.

## Risks
The risk profile is firmware contract handling: each function must validate `out_size` and status consistently. Some commands treat unsupported firmware specially, such as VLAN filter, LRO timer, link settings, and PFC/SFP behavior. RSS indirect table packing manually groups bytes into big-endian dwords, which is easy to break. PF/VF behavior differs for port state and PFC.

## Test/Build Signals
Signals include successful build with command enum definitions, link up/down transitions, MAC/VLAN/MTU changes, ethtool RSS get/set, feature toggles for TSO/RX checksum/LRO/VLAN offload/filter, statistics retrieval, pause/PFC settings, loopback tests, LED operations, and SFP EEPROM reads.
