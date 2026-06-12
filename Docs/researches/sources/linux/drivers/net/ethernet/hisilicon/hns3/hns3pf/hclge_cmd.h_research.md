# Research: sources/linux/drivers/net/ethernet/hisilicon/hns3/hns3pf/hclge_cmd.h

## Purpose

`hclge_cmd.h` is the PF driver's firmware command ABI header. It defines the descriptor payload layouts, bit positions, masks, constants, and the `hclge_cmd_send()` prototype used by HCLGE PF code to exchange control commands with hardware/firmware. The file does not implement command execution; it establishes the typed request and response structures consumed by DCB, debugfs, error handling, MAC/VLAN, queue, reset, flow director, SFP, device-specification, PHY, and WOL code.

## Important APIs/Data Structures

- `hclge_cmd_setup_basic_desc(desc, opcode, is_read)` aliases `hclge_comm_cmd_setup_basic_desc()` and is the common setup entry for all local command descriptors.
- `int hclge_cmd_send(struct hclge_hw *hw, struct hclge_desc *desc, int num)` is the file's exported command submission prototype.
- `struct hclge_misc_vector` stores the mapped vector address, IRQ number, and interrupt name.
- Queue/vector structures include `hclge_tqp_map_cmd`, `hclge_ctrl_vector_chain_cmd`, `hclge_cfg_com_tqp_queue_cmd`, `hclge_cfg_tx_queue_pointer_cmd`, and `hclge_reset_tqp_queue_cmd`.
- Buffer and traffic structures include `hclge_tx_buff_alloc_cmd`, `hclge_rx_priv_buff_cmd`, `hclge_priv_wl`, `hclge_rx_priv_wl_buf`, `hclge_rx_com_thrd`, `hclge_rx_com_wl`, `hclge_pkt_buf_alloc`, and related waterline/private/shared buffer types.
- Function/resource structures include `hclge_func_status_cmd`, `hclge_pf_res_cmd`, `hclge_cfg_param_cmd`, `hclge_vf_num_cmd`, and `hclge_dev_specs_0_cmd`/`hclge_dev_specs_1_cmd`.
- Link/MAC structures include `hclge_link_status_cmd`, `hclge_promisc_cfg_cmd`, `hclge_config_mac_mode_cmd`, `hclge_config_mac_speed_dup_cmd`, `hclge_config_auto_neg_cmd`, `hclge_sfp_info_cmd`, `hclge_config_fec_cmd`, `hclge_query_fec_stats_cmd`, and `hclge_config_max_frm_size_cmd`.
- MAC/VLAN and management table structures include `hclge_mac_vlan_tbl_entry_cmd`, `hclge_mac_mgr_tbl_entry_cmd`, `hclge_vlan_filter_ctrl_cmd`, `hclge_vlan_filter_pf_cfg_cmd`, `hclge_vlan_filter_vf_cfg_cmd`, `hclge_port_vlan_filter_bypass_cmd`, `hclge_mac_vlan_switch_cmd`, `hclge_vport_vtag_tx_cfg_cmd`, and `hclge_vport_vtag_rx_cfg_cmd`.
- Reset/loopback/diagnostic structures include `hclge_reset_cmd`, `hclge_pf_rst_done_cmd`, `hclge_common_lb_cmd`, `hclge_get_imp_bd_cmd`, and `hclge_query_ppu_pf_other_int_dfx_cmd`.
- Flow Director structures include `hclge_get_fd_mode_cmd`, `hclge_get_fd_allocation_cmd`, `hclge_set_fd_key_config_cmd`, `hclge_fd_tcam_config_*_cmd`, `hclge_fd_ad_config_cmd`, `hclge_fd_ad_cnt_read_cmd`, and `hclge_fd_user_def_cfg_cmd`.
- PHY/WOL structures include `hclge_phy_link_ksetting_0_cmd`, `hclge_phy_link_ksetting_1_cmd`, `hclge_phy_reg_cmd`, `hclge_wol_cfg_cmd`, and `hclge_query_wol_supported_cmd`.

## Control Flow

The header's control-flow contribution is declarative. Callers allocate one or more `struct hclge_desc`, call `hclge_cmd_setup_basic_desc()` with an opcode and direction, cast `desc.data` to one of the payload structures defined here, fill or inspect fields, and submit the descriptor chain with `hclge_cmd_send()`. Multi-descriptor commands rely on common command flags from `hclge_comm_cmd.h`, while this header supplies payload lengths, bitmap sizes, and per-command field definitions.

## Dependencies

The file depends on Linux type and I/O headers, `linux/etherdevice.h`, `hnae3.h`, and `hclge_comm_cmd.h`. Many fields use `__le16`, `__le32`, and `__le64`, so users must perform endian conversion. Bit macros such as `BIT()` and `GENMASK()` are assumed through included kernel headers. It forward-declares `struct hclge_dev` and `struct hclge_hw` rather than including every implementation header.

## Integration Points

This header is consumed directly by `hclge_debugfs.h` and indirectly by the debugfs implementation for MAC, VLAN, QoS, buffer, Flow Director, and reset dumps. Error handling uses the PPU diagnostic command structure and command descriptor conventions. DCB/TM code relies on queue, buffer, and TC constants. MAC, VLAN, PHY, WOL, FD, SFP, reset, and device capability paths in the PF driver share this ABI layer.

## Risks

The structures are firmware ABI and are sensitive to field ordering, size, and endian handling. Several structures rely on implicit descriptor data capacity and reserved padding; changing fields can break command compatibility. `#pragma pack(1)` around `hclge_mac_ethertype_idx_rd_cmd` is a local packing exception and must remain tightly scoped. Bit definitions differ by device generation for some features, such as promiscuous mode, so callers must choose fields according to hardware version. Multi-descriptor commands require correct `NEXT` flag handling by users.

## Test/Build Signals

Useful build signals are compile coverage of all HNS3 PF objects that include this header, because most breakage appears as structure, enum, or mask mismatch. Runtime signals include successful firmware command submission through callers of `hclge_cmd_send()`, valid debugfs dumps that parse descriptor payloads correctly, successful MAC/VLAN/queue/reset configuration, and absence of endian or struct-size related firmware command failures.
