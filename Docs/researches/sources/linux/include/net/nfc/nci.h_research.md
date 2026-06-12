# Research: sources/linux/include/net/nfc/nci.h

## Purpose
Captures the NFC Controller Interface wire protocol: packet header bitfields, opcodes, status values, RF discovery modes, command/response/notification payload structs, and NCI v2 extensions.

## Important APIs/Data Structures
`nci_ctrl_hdr`, `nci_data_hdr`, opcode packing macros, header field macros, command structs for core/RF/NFCEE operations, response structs, discovery notifications, activation notifications, and NFCEE discovery TLVs.

Source inventory: 44 structs, 0 enums, 0 callback typedefs, 160 macros, and 0 function declarations or inline helpers. Representative structs: `nci_ctrl_hdr`, `nci_data_hdr`, `nci_core_reset_cmd`, `nci_core_init_v2_cmd`, `set_config_param`, `nci_core_set_config_cmd`, `dest_spec_params`, `core_conn_create_dest_spec_params`, plus 36 more. Representative enums: none found in this header. Representative macros: `NCI_MAX_NUM_MAPPING_CONFIGS`, `NCI_MAX_NUM_RF_CONFIGS`, `NCI_MAX_NUM_CONN`, `NCI_MAX_PARAM_LEN`, `NCI_MAX_PAYLOAD_SIZE`, `NCI_MAX_PACKET_SIZE`, `NCI_MAX_LARGE_PARAMS_NCI_v2`, `NCI_VER_2_MASK`, `NCI_STATUS_OK`, `NCI_STATUS_REJECTED`, plus 150 more. Representative functions/helpers: none found in this header.

## Control Flow
NCI packets are parsed by message type, PBF, GID/OID opcode, length, and connection ID. Command builders populate packed structs, while receive paths classify responses, notifications, and data frames by the same constants.

## Dependencies
The header includes `<net/nfc/nfc.h>`. Its include guard is `__NCI_H`. Conditional build behavior is present through `CONFIG_`.

## Integration Points
Consumed by `nci_core.h` and NCI controller drivers for reset/init, config, RF discovery, interface activation, NFCEE management, and data connection setup.

## Risks
This is a byte-level ABI. Bit shifts, packed struct sizes, payload length limits, duplicated opcode names, and v1/v2 response variants must remain exact for controller interoperability.

## Test/Build Signals
Useful signals are successful compilation of translation units that include `sources/linux/include/net/nfc/nci.h`, sparse or compiler warnings around the inline helpers and packed structures, and subsystem-specific build coverage for any config-gated branches. For ABI-style headers, additional confidence comes from netlink, packet-format, or driver tests that exercise the declared constants and structures without changing their numeric values or layout.
