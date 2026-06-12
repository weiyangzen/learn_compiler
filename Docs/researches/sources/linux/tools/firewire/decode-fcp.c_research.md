# Research: sources/linux/tools/firewire/decode-fcp.c

## Purpose

`decode-fcp.c` decodes FireWire Function Control Protocol traffic carried in AV/C write-block transactions to the FCP command/response CSR offsets.

## Important APIs and Data Structures

- `decode_fcp(struct link_transaction *t)` is the exported decoder used by `nosy-dump.c`.
- `struct avc_frame` overlays the first AV/C quadlet and exposes `cts`, `ctype`, `subunit_type`, `subunit_id`, `opcode`, and `operand0` bitfields.
- `ctype_names[]`, `subunit_type_names[]`, and `opcode_info[]` map AV/C fields to readable names.
- `struct avc_opcode_info`, `struct avc_field`, and `struct avc_enum` describe optional opcode operands, though most operand decoding is skeletal.

## Control Flow

`decode_fcp()` first rejects non-`TCODE_WRITE_BLOCK_REQUEST` transactions. It reconstructs the 48-bit destination offset from the request packet, checks for FCP command or response CSR addresses, then dispatches on the AV/C `cts` field. `cts == 0` calls `decode_avc()`, which identifies the opcode and prints AV/C summary fields; other known `cts` values print protocol-specific one-line messages.

## Dependencies

The file depends on `linux/firewire-constants.h` for transaction code constants, `nosy-dump.h` for `struct link_transaction`, and the local `list.h` because `nosy-dump.h` embeds list links.

## Integration Points

It plugs into the `protocol_decoders[]` table in `nosy-dump.c`. It expects `handle_transaction()` to provide a transaction whose `request` member points at a write-block packet containing AV/C payload data.

## Risks

The decoder casts packet data directly to bitfield structs, so layout and endian assumptions are important. It does not validate that the write-block payload is long enough for `struct avc_frame`. Operand fields are named but not actually decoded, limiting diagnostic depth.

## Test and Build Signals

Build success requires FireWire constants and local nosy types. Runtime evidence is `nosy-dump --view=transaction` printing lines such as `av/c control...` for FCP write-block traffic and returning `1` to mark the transaction as decoded.
