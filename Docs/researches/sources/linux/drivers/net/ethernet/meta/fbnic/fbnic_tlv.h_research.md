# Research: sources/linux/drivers/net/ethernet/meta/fbnic/fbnic_tlv.h

## Purpose

This header defines the FBNIC firmware TLV wire format and parser API. It describes message alignment and sizing, the bitfield TLV header, attribute type indexes, parser-table entries, accessor macros, and test-message IDs used by the TLV implementation.

## Important APIs/Data Structures

- `struct fbnic_tlv_hdr` is a 32-bit little-endian header containing type/ID, reserved bits, cannot-ignore, is-message, and length.
- `struct fbnic_tlv_msg` overlays a header followed by flexible `__le32 value[]` payload.
- `enum fbnic_tlv_type` and `struct fbnic_tlv_index` define expected attribute types and maximum lengths.
- `struct fbnic_tlv_parser` maps message IDs to an attribute index and callback.
- Macros such as `FBNIC_TLV_ATTR_U32`, `FBNIC_TLV_ATTR_STRING`, and `FBNIC_TLV_PARSER` make parser/index tables compact.
- Accessor macros `fta_get_uint`, `fta_get_sint`, and `fta_get_str` simplify parser callbacks.

## Control Flow

This header does not execute parsing, but it defines the data contract used by `fbnic_tlv.c`: builders create `struct fbnic_tlv_msg` instances, parsers validate attributes against `struct fbnic_tlv_index` arrays, and parser callbacks consume a results array indexed by attribute ID.

## Dependencies

It depends on byte-order bitfield definitions, alignment and bit macros, constants, and Linux integer types. It forward-declares `struct fbnic_dev` for TLV test creation without requiring the full driver device definition.

## Integration Points

- Firmware mailbox and command code can include this header to build messages or parse responses.
- `fbnic_tlv.c` implements all declared functions and exports the test index/parser.
- Higher-level firmware functions can compose parser tables using `FBNIC_TLV_MSG_TEST` and `FBNIC_TLV_MSG_ERROR`.

## Risks

- The header bitfield layout is endian-sensitive. Architectures must define either little-endian or big-endian bitfield macros correctly.
- `FBNIC_TLV_RESULTS_MAX` limits valid attribute IDs in parser results; index tables with IDs above that limit are rejected.
- Length semantics are subtle: top-level message length is in dwords, attribute length is in bytes including the header.
- `TLV_MAX_DATA` is tied to page size and a 512-byte reserve, so payload expectations must fit within a single page.

## Test/Build Signals

- Compile tests should cover users that define parser tables, nested attributes, and integer writer macros.
- Parser tests should validate that each index macro produces expected type and length constraints.
- Cross-endian or sparse-style review should confirm TLV bitfields match the documented wire layout.
