# Research: sources/linux/drivers/s390/net/qeth_core_mpc.h

## Purpose

`qeth_core_mpc.h` defines the qeth MPC and IPA hardware protocol contract. It names adapter/card types, link and routing types, IPA commands, return codes, assist flags, adapter-parameter commands, diagnostic commands, VNICC and bridge-port formats, address-notification payloads, IPA command headers, fixed command template declarations, template sizes, and byte-offset helpers.

## Important APIs/Data Structures

- `struct qeth_ipa_caps` stores `supported` and `enabled` capability bitmasks. Inline helpers and macros such as `qeth_ipa_caps_supported()`, `qeth_adp_supported()`, `qeth_is_supported()`, and `qeth_is_ipafunc_supported()` check those masks.
- `enum qeth_card_types`, `enum qeth_link_types`, `enum qeth_routing_types`, `enum qeth_ipa_cmds`, `enum qeth_ipa_return_codes`, and `enum qeth_ipa_funcs` define the core vocabulary for device type, link type, routing mode, IPA command, IPA status, and assist support.
- IPA payload structs include `qeth_ipacmd_setdelip4`, `qeth_ipacmd_setdelip6`, `qeth_ipacmd_setassparms`, `qeth_ipacmd_setadpparms`, `qeth_ipacmd_diagass`, `qeth_ipacmd_vnicc`, `qeth_ipacmd_setbridgeport`, local-address notifications, and address-change notifications.
- `struct qeth_ipacmd_hdr` and `struct qeth_ipa_cmd` define the common IPA header and command union used by the control path.
- Template declarations such as `IPA_PDU_HEADER`, `CM_ENABLE`, `CM_SETUP`, `ULP_ENABLE`, `ULP_SETUP`, `DM_ACT`, `IDX_ACTIVATE_READ`, and `IDX_ACTIVATE_WRITE` are implemented by `qeth_core_mpc.c`.
- Offset macros such as `QETH_CM_ENABLE_FILTER_TOKEN()`, `QETH_ULP_ENABLE_RESP_MAX_MTU()`, `QETH_IPA_PDU_LEN_TOTAL()`, and `QETH_IDX_ACT_FUNC_LEVEL()` address fields inside fixed MPC templates.
- `PDU_ENCAPSULATION()` and `IS_IPA()` identify encapsulated IPA payloads inside received MPC frames.

## Control Flow

- The core initializes a command buffer by copying one of the constant templates, then uses this header's offset macros to patch tokens, destination addresses, connection IDs, protocol type, sequence numbers, MTU fields, and IDX activation values.
- IPA command allocation builds an `IPA_PDU_HEADER`, appends `struct qeth_ipa_cmd`, sets `struct qeth_ipacmd_hdr`, and later matches replies by the IPA sequence number.
- Capability discovery fills `struct qeth_ipa_caps` for IPv4, IPv6, adapter parameters, VNICC, and bridge-port support. Later feature and sysfs/netdev operations use the inline helpers to gate commands.
- Assist commands use nested headers: `qeth_ipacmd_setassparms_hdr` for checksum/TSO/ARP assists and `qeth_ipacmd_setadpparms_hdr` for adapter operations such as MAC, SNMP, OAT, card info, switch attributes, promisc, diagnostic assist, and isolation.
- Adapter-initiated events such as address changes, bridge-port state changes, local-address registration, STOPLAN, and STARTLAN are parsed through the same `struct qeth_ipa_cmd` union.

## Dependencies

- s390 qeth UAPI definitions from `<asm/qeth.h>`, including user-visible query structures and command constants consumed by ioctl paths.
- Ethernet and IPv6 UAPI headers for `ETH_ALEN`, Ethernet constants, and `struct in6_addr`.
- `qeth_core.h` includes this header and combines these protocol types with the card, queue, and netdev runtime model.
- `qeth_core_mpc.c` provides the fixed byte arrays and lookup helpers declared here.

## Integration Points

- MPC initialization in `qeth_core_main.c` uses the fixed command templates and offset macros for IDX, CM, ULP, and DM activation.
- IPA helpers in the core use `struct qeth_ipa_cmd`, command enums, protocol-version fields, and data-size macros (`IPA_DATA_SIZEOF`, `SETASS_DATA_SIZEOF`, `SETADP_DATA_SIZEOF`, `VNICC_DATA_SIZEOF`, `SBP_DATA_SIZEOF`) to size command buffers safely.
- Layer-specific qeth modules use the command enums, capability masks, address/MAC/VLAN command payloads, routing types, VNICC, bridge-port, and local-address structures to program L2/L3 behavior.
- User-facing SNMP and OAT ioctl paths depend on the adapter-parameter structs in this header.

## Risks

- Most structures are packed or represent firmware-defined byte layouts. Padding, endian, field-size, or flexible-array changes can corrupt command payloads.
- Offset macros point into opaque byte templates. They are brittle by nature and must stay synchronized with the constants in `qeth_core_mpc.c`.
- Capability masks are used as both supported and enabled state; confusing those fields can expose features that the adapter did not accept.
- Some return-code enum values overlap across command families, so diagnostics and behavior must interpret them in command context.
- `PDU_ENCAPSULATION()` computes a pointer from lengths inside a received buffer. Callers must validate received data lengths before trusting nested IPA payloads.

## Test/Build Signals

- Build signal: all qeth core and layer modules must agree on these struct sizes, enum names, template declarations, and helper macros.
- Bring-up signal: successful IDX/CM/ULP/DM setup and IPA command exchange validates the most important template offsets and command header fields.
- Feature signal: checksum, TSO, adapter parameters, diagnostic assist, VNICC, bridge-port, local-address, OAT, SNMP, and isolation operations each exercise different command payload unions.
- Error-path signal: readable IPA debug messages from `qeth_get_ipa_msg()` and correct handling of command-specific return codes indicate that return-code definitions remain aligned with the core logic.
