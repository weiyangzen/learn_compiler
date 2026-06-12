# Research: sources/linux/drivers/net/ethernet/qlogic/qed/qed_mfw_hsi.h

## Purpose

`qed_mfw_hsi.h` defines the management firmware host software interface for the QED driver. It is a layout and protocol contract: shared-memory sections, mailbox structures, command/response codes, bitfields, NVM image formats, link/media/transceiver definitions, DCBX/LLDP layouts, resource protocols, TLV IDs, trace metadata, and NVM configuration structures.

This file is not an algorithmic implementation. Its purpose is to let driver code such as `qed_mcp.c` compute exact offsets into MCP scratchpad/shared memory and pack/unpack mailbox parameters in the format expected by MFW.

## Important APIs and Data Structures

- Shared-memory addressing:
  - `offsize_t`, `OFFSIZE_*`, `SECTION_OFFSET()`, `QED_SECTION_SIZE()`, `SECTION_ADDR()`, and `SECTION_OFFSIZE_ADDR()` encode and decode section offsets/sizes from `struct mcp_public_data.sections`.
  - `MCP_GLOB_PATH_MAX`, `MCP_PORT_MAX`, `MCP_GLOB_PORT_MAX`, and `MCP_GLOB_FUNC_MAX` define public-data array bounds.
- Link and PHY:
  - `struct eth_phy_cfg` is the driver-to-MFW link configuration payload. It contains speed, pause, advertised speed, loopback, EEE config, link modes, FEC mode, and extended speed fields.
  - `struct public_port` contains live per-port firmware state such as link status, media type, transceiver data, EEE status, OEM/UFP config, LLDP/DCBX MIBs, and port statistics.
  - `LINK_STATUS_*`, `MEDIA_*`, `ETH_TRANSCEIVER_*`, `EEE_*`, `FEC_*`, and `ETH_EXT_*` constants define the bit-level interpretation of link status and configuration.
- Function/global/path shared memory:
  - `struct public_global` stores global firmware information such as MFW version, running bundle, device configuration, and global status.
  - `struct public_path` stores path-level data such as VF FLR bitmaps and process-kill counters.
  - `struct public_func` stores per-function configuration, status, MAC, WWNs, outer VLAN/S-tag, MTU, driver version, OEM function config, and DCBX-related data.
- Mailboxes:
  - `struct public_drv_mb` is the driver-to-MFW command mailbox plus MFW response fields, pulse fields, and `union drv_union_data`.
  - `struct public_mfw_mb` is the MFW-to-driver event mailbox with supported message count, message bitmap bytes, and ack bytes.
  - `enum drv_msg_code_enum` defines driver mailbox commands, including NVM, MCP reset/halt, stats, transceiver read, BIST, resource commands, mdump, feature support, load/unload, link init/reset, DCBX, management updates, VF MSI-X, debug data, and management status.
  - `enum fw_msg_code_enum` defines MFW responses such as OK/error, NVM status, transceiver status, load grant/refusal variants, unload states, resource allocation status, VF MSI-X completion, and debug-data status.
  - `enum MFW_DRV_MSG_TYPE` defines asynchronous MFW event indexes consumed by the driver.
- Resource and diagnostics payloads:
  - Resource command opcodes and masks (`RESOURCE_CMD_*`, `RESOURCE_OPCODE_*`) define the generic MFW resource lock protocol.
  - `struct resource_info` in the mailbox union carries resource allocation data.
  - Mdumps use `mdump_*` structures and `DRV_MSG_CODE_MDUMP_*` subcommands.
  - Debug-data send size and feature support masks define optional diagnostic upload behavior.
- NVM and config:
  - `struct nvm_cfg1`, `struct nvm_cfg1_glob`, `struct nvm_cfg1_path`, `struct nvm_cfg1_port`, and `struct nvm_cfg1_func` describe NVM configuration tables for global, path, port, and function data.
  - `enum nvm_image_type`, `struct nvm_dir`, `struct nvm_image`, and related fixed-area macros describe image directory and flash layout metadata.
  - `struct nvm_meta_bin_t` and option metadata masks describe configurable NVM option metadata.
- DCBX/LLDP/TLV:
  - LLDP and DCBX structures define local/remote/admin/operational MIB payloads, ETS/PFC/app priority data, system TLVs, and DSCP maps.
  - `enum tlvs` lists many management TLV IDs used for device, PCI, port, LLDP, DCBX, Ethernet, FCoE, and iSCSI reporting.

## Control Flow

Driver code first discovers the MCP scratchpad base from registers, then uses `SECTION_OFFSIZE_ADDR()` to read each `public_sections` entry from `struct mcp_public_data`. The offsize entries are passed through `SECTION_ADDR()` to compute addresses for per-PF `public_drv_mb`/`public_mfw_mb`, per-port `public_port`, per-path `public_path`, or per-function `public_func`.

Mailbox control flow is encoded by `public_drv_mb`. The driver writes optional `union_data`, writes `drv_mb_param`, and finally writes `drv_mb_header` with `DRV_MSG_CODE_* | sequence`. MFW responds by writing `fw_mb_header` with `FW_MSG_CODE_* | sequence` and `fw_mb_param`, optionally updating the same union data area.

Asynchronous event flow is encoded by `public_mfw_mb`. MFW advertises how many event slots are supported in `sup_msgs`, writes message bytes in `msg[]`, and expects the driver to mirror acknowledged bytes into `ack[]`. The event index values come from `enum MFW_DRV_MSG_TYPE`.

Link flow uses `struct eth_phy_cfg` for driver requests and `struct public_port.link_status` plus related fields for MFW status. The driver sets fields such as `ETH_PAUSE_*`, `EEE_CFG_*`, `FEC_FORCE_MODE_*`, `ETH_EXT_SPEED_*`, and `ETH_EXT_ADV_SPEED_*`; it reads back `LINK_STATUS_*`, `EEE_*`, and transceiver/media fields.

NVM flow uses command codes and packed parameter masks to describe offsets, lengths, image types, NVM config options, and file-transfer progress. Larger transfers are split around `MCP_DRV_NVM_BUF_LEN` and transceiver I2C reads around `MAX_I2C_TRANSACTION_SIZE`.

## Dependencies

The file assumes Linux integer types and common macros such as `BIT()` and `offsetof()` are available through includers. It depends on firmware/hardware register constants such as `MCP_REG_SCRATCH` and `CPU_SPAD_BASE` from surrounding QED HSI/register headers. It also relies on QED bitfield helper macros (`GET_FIELD`, `SET_MFW_FIELD`, `QED_MFW_GET_FIELD`, `QED_MFW_SET_FIELD`) being used consistently by implementation code.

The main implementation dependency in this work item is `qed_mcp.c`, which consumes the mailbox, shared-memory, link, transceiver, resource, NVM, and capability definitions. `qed_mcp.h` exposes driver-facing structures that often mirror or translate these HSI fields.

## Integration Points

- MCP shared-memory initialization uses `mcp_public_data`, `public_sections`, `public_drv_mb`, `public_mfw_mb`, `public_port`, `public_path`, and `public_func`.
- Link management integrates through `eth_phy_cfg`, `public_port.link_status`, media/transceiver constants, EEE/FEC/extended speed masks, and NVM port default speed/FEC fields.
- Load/unload and driver lifecycle integrate through `DRV_MSG_CODE_LOAD_REQ`, `load_req_stc`, `load_rsp_stc`, HSI version masks, driver role fields, force-load fields, and load/unload response codes.
- SR-IOV integrates through VF bitmap constants, `public_path.mcp_vf_disabled`, `public_func.drv_ack_vf_disabled`, and VF MSI-X command parameters.
- DCBX/LLDP integrates through DCBX MIB structures and MFW event indexes for remote LLDP, remote MIB, operational MIB, admin config, and received TLVs.
- NVM, BIST, image lookup, and transceiver diagnostics integrate through NVM command masks, BIST constants, image directory/types, NVM config tables, and I2C/transceiver read parameters.
- Diagnostics/recovery integrate through process-kill counters, mdump structures/subcommands, trace metadata, debug-data send command fields, and management lockdown status.

## Risks

- This header defines ABI-like shared-memory layouts. Field reordering, size changes, or wrong packing assumptions can break communication with existing firmware.
- Offsets and sizes are encoded in DWORD units, while many driver operations work in bytes. Misusing `SECTION_OFFSET()`, `QED_SECTION_SIZE()`, or raw offsize values can shift addresses by a factor of four.
- Several masks have similar names across driver-facing and firmware-facing domains. For example, extended speed capability masks in NVM, `eth_phy_cfg`, and `qed_mcp.h` are related but not identical.
- Mailbox commands and responses are encoded in the upper 16 bits while sequence numbers occupy the lower 16 bits. Forgetting to mask with `DRV_MSG_CODE_MASK` or `FW_MSG_CODE_MASK` can make valid responses look invalid.
- Endianness expectations are not uniform: MFW event mailbox bytes are treated as big-endian by `qed_mcp.c`, while some payloads are arranged for 32-bit PCI swap behavior.
- Feature bits describe optional firmware behavior. Driver code must handle `FW_MSG_CODE_UNSUPPORTED` and absent `FW_MB_PARAM_FEATURE_SUPPORT_*` bits without assuming modern firmware.
- NVM structures describe flash images and update metadata. Incorrect use of length, offset, sequence, or image-type fields can affect persistent device configuration or firmware images.

## Test and Build Signals

- Compile coverage of `qed_mcp.c` against this header catches many contract mismatches: missing command constants, changed struct members, bad enum names, or incompatible payload sizes.
- Runtime initialization should show valid public section offsets, nonzero MFW supported message count, valid MFW version reads, and correct per-port/per-function SHMEM addresses.
- Mailbox tests should verify that command codes, response codes, and sequence masking interoperate with MFW across both success and unsupported-command cases.
- Link tests should cover legacy speeds, extended speeds, FEC modes, EEE fields, transceiver presence/type reporting, and media/board config reads.
- NVM tests should cover BIST image enumeration, NVM config get/set option flags, raw NVRAM read/write chunking, and transceiver I2C reads capped to `MAX_I2C_TRANSACTION_SIZE`.
- Event tests should verify that every supported `MFW_DRV_MSG_TYPE` index used by the driver is within `MFW_DRV_MSG_MAX` and is acked through the matching `public_mfw_mb.ack[]` slot.
