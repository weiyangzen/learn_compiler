# Research: sources/linux/drivers/net/ethernet/chelsio/cxgb4/t4fw_api.h

## Purpose

`t4fw_api.h` is the Chelsio T4/T5/T6 firmware ABI description used by host drivers to construct work requests, mailbox firmware commands, virtual-interface commands, queue allocation commands, port queries, RSS configuration, statistics requests, device log access, and offload/TLS/crypto descriptors. It is a protocol header, not executable driver logic: the value of the file is in stable structure layouts, big-endian field types, command opcodes, return codes, and bitfield pack/unpack macros which must match firmware exactly.

## Important APIs/Data Structures

- `enum fw_retval` maps firmware completion values to errno-like meanings such as `FW_SUCCESS`, `FW_EINVAL`, `FW_EBUSY`, `FW_ETIMEDOUT`, and storage/network/offload-specific errors.
- `enum fw_wr_opcodes`, `struct fw_wr_hdr`, and `FW_WR_*` macros define the common work request envelope used for Ethernet, offload, RDMA, iSCSI, TLS, crypto, filter, and firmware-command work requests.
- Filter/offload request formats include `struct fw_filter_wr`, `struct fw_filter2_wr`, `struct fw_ulptx_wr`, `struct fw_tp_wr`, `struct fw_eth_tx_pkt_wr`, `struct fw_eth_tx_eo_wr`, `struct fw_ofld_connection_wr`, `struct fw_flowc_wr`, and `struct fw_ofld_tx_data_wr`.
- Firmware command ABI starts with `enum fw_cmd_opcodes`, `struct fw_cmd_hdr`, `FW_CMD_*` bit macros, and `FW_LEN16()`. Command payloads include `fw_ldst_cmd`, `fw_reset_cmd`, `fw_hello_cmd`, `fw_bye_cmd`, `fw_initialize_cmd`, `fw_caps_config_cmd`, `fw_params_cmd`, `fw_pfvf_cmd`, `fw_iq_cmd`, egress queue commands, VI commands, ACL commands, port commands, RSS commands, scheduler commands, CLIP commands, error/debug/HMA/devlog commands, and firmware image headers.
- Virtual-interface and VF resource structures are central to the `cxgb4vf` subset: `struct fw_pfvf_cmd`, `struct fw_iq_cmd`, `struct fw_eq_eth_cmd`, `struct fw_vi_cmd`, `struct fw_vi_mac_cmd`, `struct fw_vi_rxmode_cmd`, `struct fw_vi_enable_cmd`, `struct fw_vi_stats_cmd`, `struct fw_acl_mac_cmd`, and `struct fw_acl_vlan_cmd`.
- Port/link ABI includes `enum fw_port_cap`, 32-bit `FW_PORT_CAP32_*` capability bits, `enum fw_port_type`, `enum fw_port_module_type`, `enum fw_port_action`, `struct fw_port_cmd`, `struct fw_port_stats_cmd`, and loopback/statistics indexes.
- Firmware version and diagnostics data include `struct fw_hdr`, `FW_HDR_FW_VER_*` macros, `struct fw_devlog_e`, `struct fw_devlog_cmd`, `struct fw_error_cmd`, and `struct fw_debug_cmd`.

## Control Flow

This header has no runtime control flow. Its implicit flow is command construction and reply decoding:

1. Driver code selects an opcode from `enum fw_cmd_opcodes` or `enum fw_wr_opcodes`.
2. Driver code initializes a packed big-endian command/work-request struct.
3. Driver code uses `*_V()` macros to pack fields, `*_F` macros for boolean flags, and `*_G()` macros to decode returned fields.
4. Firmware returns status in fields such as `FW_CMD_RETVAL_G()` or command-specific reply fields.
5. Higher-level driver logic converts those replies into Linux netdev, queue, link, statistics, or debug state.

The file also encodes compatibility paths, for example 16-bit and 32-bit port capability formats and firmware-header interface version fields.

## Dependencies

The file depends on Linux integer/endian typedefs and macros being available from including translation units: `__be16`, `__be32`, `__be64`, `__u8`, `u8`, and `ETH_ALEN` appear in structure definitions. It also assumes firmware-facing command buffers are laid out exactly as declared; callers must handle endianness before sending commands to hardware/firmware. Within this work item, `cxgb4vf_main.c` consumes many definitions from this header indirectly through `t4vf_common.h`, especially `FW_RSS_GLB_CONFIG_CMD_MODE_BASICVIRTUAL`, `FW_PARAMS_*`, `FW_PORT_CAP32_*`, `FW_PORT_TYPE_*`, `FW_PORT_MOD_TYPE_*`, `FW_HDR_FW_VER_*`, and VI/queue command concepts.

## Integration Points

- VF initialization uses PF/VF and parameter command definitions to discover VF resources, RSS mode, firmware revision, and feature capability.
- Queue setup uses `FW_IQ_CMD` and `FW_EQ_ETH_CMD` ABI concepts to allocate ingress queues, free lists, and Ethernet TX queues through helper routines declared elsewhere.
- Netdev operations use VI, VI MAC, VI RX mode, VI enable, ACL MAC, ACL VLAN, and VI statistics command formats.
- Ethtool integration maps firmware port types and `FW_PORT_CAP32_*` bits into ethtool link modes and FEC settings.
- Debug paths expose firmware mailbox logs, register maps, and firmware version information derived from the ABI macros.

## Risks

- ABI drift is the main risk: field offsets, sizes, endian annotations, opcode values, or bit shifts must remain synchronized with firmware.
- The file uses many manually paired `*_S`, `*_M`, `*_V`, and `*_G` macros; a wrong mask or shift can silently corrupt firmware commands.
- Some structures include large unions and overlapping command interpretations, so callers must select the correct union arm for the opcode/action.
- Several capabilities have old and new encodings; mixing 16-bit `FW_PORT_CAP_*` with 32-bit `FW_PORT_CAP32_*` would produce wrong link reporting.
- No local type checking enforces command length units. `FW_LEN16()` helps, but callers can still send an incorrect `len16` if hand-coded.

## Test/Build Signals

- Header-level validation comes from compiling consumers which instantiate these structures and use the macros.
- Useful checks include kernel builds of Chelsio PF/VF drivers, sparse/endian warnings around `__be*` fields, and runtime firmware mailbox command success.
- For this subset, successful `cxgb4vf` compilation and correct ethtool/link/statistics behavior are practical signals that the ABI definitions used by the VF path remain coherent.
