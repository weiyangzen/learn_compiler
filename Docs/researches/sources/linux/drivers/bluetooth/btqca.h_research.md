# Research: sources/linux/drivers/bluetooth/btqca.h

## Purpose
Defines the Qualcomm Atheros Bluetooth EDL/TLV protocol constants, SoC classification enums, firmware-configuration structure, on-wire packet layouts, and shared API declarations used by Qualcomm transport drivers.

## Important APIs/data structures
- EDL opcode and event constants such as `EDL_PATCH_CMD_OPCODE`, `EDL_NVM_ACCESS_OPCODE`, `EDL_PATCH_VER_REQ_CMD`, `EDL_PATCH_TLV_REQ_CMD`, and `QCA_PRE_SHUTDOWN_CMD`.
- TLV-related limits and enums: `MAX_SIZE_PER_TLV_SEGMENT`, `enum qca_tlv_dnld_mode`, and `enum qca_tlv_type`.
- `enum qca_btsoc_type` classifies supported controllers from Rome through WCN7850.
- `struct qca_fw_config` carries the active firmware/NVM file choice, user baud rate, inferred download semantics, and BDADDR read from NVM.
- Packed wire structs: `edl_event_hdr`, `qca_btsoc_version`, `tlv_seg_resp`, `tlv_type_patch`, `tlv_type_nvm`, and `tlv_type_hdr`.
- Public helper declarations include `qca_uart_setup()`, `qca_read_soc_version()`, `qca_set_bdaddr_rome()`, `qca_set_bdaddr()`, and `qca_send_pre_shutdown_cmd()`.

## Control flow
- The header has no executable code, but it defines the protocol vocabulary for every major action in `btqca.c`.
- The download-mode enum determines whether callers expect vendor events, command-complete events, both, or neither during TLV transfers.
- `enum qca_btsoc_type` is the main branch key for filename selection, event-format handling, logging disablement, and Microsoft vendor opcode support in the implementation.
- The `CONFIG_BT_QCA` guard either exposes the real helpers or supplies inline `-EOPNOTSUPP` stubs.

## Dependencies
- Depends on kernel integer types, endianness annotations, and Bluetooth address types like `bdaddr_t`.
- Intended for use with Bluetooth HCI core types such as `struct hci_dev`.

## Integration points
- Included by shared Qualcomm support code and transport drivers that need Qualcomm setup/shutdown behavior.
- Serves as the ABI between transport-specific code and the shared setup logic in `btqca.c`.
- Encodes both older Rome-style commands and newer WCN/QCA-family behaviors in one protocol header.

## Risks
- The protocol layout is packed and byte-sensitive; small declaration mistakes would corrupt firmware download or version parsing.
- The SoC-type enum is central to control flow but unvalidated at compile time across call sites; a wrong enum value can select the wrong files and event format.
- Stubbed inline implementations can hide configuration problems until runtime.

## Test/build signals
- Build signals are the `CONFIG_BT_QCA` conditional declarations and the requirement that consumers compile against the same packed structure layout.
- Runtime signals depend on transport code using these constants consistently when issuing EDL commands and parsing their responses.
