# Research: sources/linux/drivers/net/wireless/intel/iwlwifi/fw/file.h

## Purpose
`file.h` defines iwlwifi firmware file formats, TLV IDs, firmware API/capability bit numbers, debug TLV layouts, and helper macros used while parsing `.ucode`, PNVM, debug, BIOS-command, and FSEQ metadata.

## Important APIs/data structures
- Legacy firmware header: `struct iwl_ucode_header`.
- TLV firmware header and entries: `struct iwl_tlv_ucode_header`, `struct iwl_ucode_tlv`, `enum iwl_ucode_tlv_type`, `IWL_TLV_UCODE_MAGIC`.
- API/capability bit enums: `enum iwl_ucode_tlv_api` and `enum iwl_ucode_tlv_capa`.
- Firmware version and section helpers: `IWL_UCODE_MAJOR/MINOR/API/SERIAL`, `CPU1_CPU2_SEPARATOR_SECTION`, and `PAGING_SEPARATOR_SECTION`.
- Debug TLV layouts: register ops, monitor destinations, memory segments, debug config host commands, trigger TLVs, and trigger-specific payload structures.
- Command metadata: `struct iwl_fw_cmd_version`, `struct iwl_fw_cmd_bios_table`, and `IWL_FW_CMD_VER_UNKNOWN`.
- Helpers `iwl_tlv_array_len()` and `iwl_tlv_array_len_with_size()` validate variable-array TLV sizes.

## Control flow
The header itself provides only inline size calculation. Firmware parsing code reads TLV headers, switches on `type`, and interprets `data[]` according to these definitions. Debug configuration code later sends embedded host commands and evaluates trigger TLVs according to the layouts defined here.

## Dependencies
- Linux netdevice/nl80211 types for interface IDs used in debug triggers.
- Bitwise enum typing to support sparse checks for API/capability bits.
- Many firmware API headers elsewhere must keep command IDs and structures consistent with these TLV contracts.

## Integration points
- `img.h` stores parsed capability, image, PNVM, and debug structures that originate from these TLVs.
- `img.c` searches `struct iwl_fw_cmd_version` and `struct iwl_fw_cmd_bios_table` arrays.
- `dbg.c` consumes debug destination/config/trigger structures.
- `pnvm.c` parses `IWL_UCODE_TLV_PNVM_*`, `IWL_UCODE_TLV_HW_TYPE`, `IWL_UCODE_TLV_SEC_RT`, and `IWL_UCODE_TLV_MEM_DESC`.

## Risks
- TLV numeric values are firmware ABI and must remain stable.
- The API/capability enums use non-contiguous bit values and sparse bitwise types; casual renumbering would break feature detection.
- Debug trigger/config structures are variable length; parser length checks must use the helper macros or equivalent validation.
- Version comments and compatibility notes matter because multiple firmware generations use the same driver.

## Test/build signals
- Firmware parser tests should cover known TLV files, unknown TLVs, padded lengths, and malformed variable arrays.
- Compile with sparse where possible to catch bitwise API/capability misuse.
- Feature-gating regressions often show up as commands sent with wrong versions or missing debug/PNVM/regulatory behavior.
