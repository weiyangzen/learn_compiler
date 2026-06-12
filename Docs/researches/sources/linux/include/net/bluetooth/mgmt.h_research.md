# Research: sources/linux/include/net/bluetooth/mgmt.h

## Purpose

This header defines the BlueZ Bluetooth management protocol ABI used between kernel Bluetooth management code and management clients. It is a wire-format contract: command opcodes, event opcodes, status values, setting bits, capability flags, and packed request/response/event payload structures are all declared here.

## Important APIs/data structures

- `struct mgmt_hdr` is the common management packet header with little-endian `opcode`, controller `index`, and payload `len`.
- `struct mgmt_tlv` and `struct mgmt_tlv_hdr` describe extensible type-length-value payloads and use a `static_assert` to keep the flexible array immediately after the grouped header.
- `struct mgmt_addr_info` is the reusable Bluetooth address plus address type tuple. Many commands and events embed it, and `MGMT_ADDR_INFO_SIZE` fixes its wire size.
- `MGMT_STATUS_*` values enumerate command completion/status errors.
- `MGMT_OP_*` constants define commands from basic controller discovery (`READ_VERSION`, `READ_INDEX_LIST`, `READ_INFO`) through pairing, discovery, advertising, PHY configuration, mesh, experimental features, device flags, and HCI command sync.
- `struct mgmt_cp_*` command payloads and `struct mgmt_rp_*` response payloads are all `__packed` and usually accompanied by `MGMT_*_SIZE` constants for minimum fixed payload lengths.
- `MGMT_EV_*` constants and `struct mgmt_ev_*` payloads define asynchronous controller/device events such as settings changes, pairing prompts, discovery results, advertising monitor notifications, suspend/resume, and mesh events.

## Control flow

The header does not implement runtime control flow. It defines the packet grammar used by a management dispatcher elsewhere: a receiver reads `mgmt_hdr`, switches on `opcode`, validates `len` against the corresponding `MGMT_*_SIZE` and flexible-array counts, executes controller logic, and returns `mgmt_rp_*` payloads or emits `mgmt_ev_*` events. Event consumers similarly switch on `MGMT_EV_*` and decode the packed event body.

## Dependencies

The file depends on Bluetooth and kernel type definitions visible to including code: `bdaddr_t`, `HCI_MAX_NAME_LENGTH`, `HCI_MAX_SHORT_NAME_LENGTH`, `HCI_MAX_AD_LENGTH`, integer aliases such as `__u8`/`__le16`, `BIT()`, `offsetof()`, `__struct_group()`, `static_assert`, and `__packed`. The header itself contains no include guard in this snapshot, so it relies on inclusion context and upstream ordering.

## Integration points

Management command handlers consume the `MGMT_OP_*` constants and `mgmt_cp_*` payload definitions. Event generation paths use `MGMT_EV_*` and `mgmt_ev_*`. User-facing management clients depend on the same wire layout, making this header a cross-boundary ABI. The packed address, key, advertising, OOB, PHY, mesh, and monitor structures connect HCI/controller state to management socket messages.

## Risks

The main risk is ABI drift: changing field order, field size, packing, opcode values, or `MGMT_*_SIZE` constants can break user space. Flexible arrays such as `opcodes[]`, `addr[]`, `eir[]`, `data[]`, `patterns[]`, and `params[]` require strict length validation by callers. All multibyte fields are little-endian wire fields, so accidental host-endian handling would corrupt protocol behavior. The TLV comment explicitly warns that new header members must remain inside the `__struct_group()` block.

## Test/build signals

Compile coverage should catch missing prerequisite types/macros and struct layout syntax errors. More meaningful validation comes from Bluetooth management command tests that compare encoded payload sizes, reject malformed lengths, and verify command/event compatibility. ABI-sensitive checks should cover representative fixed-size commands plus flexible payloads such as advertising data, experimental features, blocked keys, mesh send, and HCI command sync.
