# Research: sources/linux/drivers/net/ethernet/qlogic/qed/qed_mng_tlv.c

## Purpose
`qed_mng_tlv.c` handles management firmware TLV requests. It reads a TLV request buffer from MCP shared memory, determines which driver data groups are requested, fills requested values from QED driver TLV providers, writes changed TLVs back to shared memory, and acknowledges completion to firmware.

## Important APIs/Data Structures
- `qed_mfw_process_tlv_req()` is the external entry point for processing one MFW TLV request.
- `qed_mfw_get_tlv_group()` maps `DRV_TLV_*` IDs into `QED_MFW_TLV_GENERIC`, `QED_MFW_TLV_ETH`, `QED_MFW_TLV_FCOE`, or `QED_MFW_TLV_ISCSI`.
- `qed_mfw_update_tlvs()` allocates `union qed_mfw_tlv_data`, calls `qed_mfw_fill_tlv_data()`, walks the raw TLV buffer, and copies available values into the request.
- `qed_mfw_get_gen_tlv_value()`, `qed_mfw_get_eth_tlv_value()`, `qed_mfw_get_fcoe_tlv_value()`, and `qed_mfw_get_iscsi_tlv_value()` are large switch tables that return a pointer and byte length for a requested TLV if its `*_set` flag is true.
- `struct qed_tlv_parsed_buf` stores either a direct value pointer or a small local data buffer for transformed TLV values such as feature flags and formatted timestamps.

## Control Flow
`qed_mfw_process_tlv_req()` locates the `PUBLIC_GLOBAL` data pointer and size, allocates a local buffer, and copies the firmware-provided TLV stream from shared memory while converting each 32-bit word from MCP big-endian representation into the local little-endian TLV layout. It then walks the TLV headers to compute a requested group mask, removes groups that do not match the current function personality, updates the remaining groups through `qed_mfw_update_tlvs()`, writes the modified buffer back with the inverse endian conversion, and sends `DRV_MSG_CODE_GET_TLV_DONE` through `qed_mcp_cmd()`.

## Dependencies
The file depends on MCP/shared-memory definitions and accessors from `qed_mcp.h`, register/shared memory helpers from `qed_reg_addr.h`, hardware read/write APIs from `qed_hw.h`, and QED personality predicates from `qed.h`. TLV source data is supplied by `qed_mfw_fill_tlv_data()`, which is not defined in this file.

## Integration Points
This module integrates the driver with management firmware inventory/telemetry collection. It supports Ethernet, FCoE, iSCSI, and NVMeTCP personalities, with NVMeTCP using the iSCSI TLV group eligibility path. It uses shared memory format conventions expected by MCP and marks updated TLVs with `QED_DRV_TLV_FLAGS_CHANGED`.

## Risks
The TLV walking loop trusts `tlv_length` from firmware to advance through the buffer; malformed lengths could skip data or create an invalid traversal if the shared memory request is corrupt. Many TLV value cases return pointers into packed driver structures, so struct layout and length constants must remain aligned with firmware contracts. Timestamp formatting uses a fixed 14-byte scratch buffer and silently clamps invalid fields to zero.

## Test/Build Signals
Build coverage requires the full QED driver to compile with MCP TLV structures available. Runtime signals include successful `DRV_MSG_CODE_GET_TLV_DONE`, verbose TLV logs, and absence of warnings from the `len > 4 * tlv_length` guard. Personality-specific tests should confirm that unsupported groups are skipped and that updated TLVs are endian-correct in shared memory.
