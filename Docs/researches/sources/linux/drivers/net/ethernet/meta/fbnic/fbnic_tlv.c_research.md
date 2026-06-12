# Research: sources/linux/drivers/net/ethernet/meta/fbnic/fbnic_tlv.c

## Purpose

This file implements the FBNIC firmware TLV message builder, attribute parser, typed accessors, nested/array parsing, and a self-test message/parser pair. It is the common serialization layer for host-firmware messages that use little-endian TLV headers and page-sized buffers.

## Important APIs/Data Structures

- `fbnic_tlv_msg_alloc()` allocates a page and initializes a message header.
- Attribute writers include flag, raw value, integer, MAC address, string, nested start, and nested stop helpers.
- Attribute readers include unsigned, signed, string, value pointer, boolean presence, and MAC address copy helpers.
- `fbnic_tlv_attr_parse()`, `fbnic_tlv_attr_parse_array()`, and `fbnic_tlv_msg_parse()` validate and dispatch firmware messages through parser definitions.
- `fbnic_tlv_test_create()` and `fbnic_tlv_parser_test()` build and validate a representative nested TLV message.

## Control Flow

Message construction starts with a page-backed `struct fbnic_tlv_msg` whose header length is one dword. Attribute insertion checks remaining page space, writes an attribute header and data, zero-pads unaligned values, and advances the parent message length in dword units. Nested attributes temporarily store length in dwords until `fbnic_tlv_attr_nest_stop()` converts the nested length to bytes.

Parsing checks that the top-level header is a message, validates total length against page size, finds a parser by message ID, parses attributes into a result array, and calls the parser callback. Attribute validation rejects message headers in attributes, out-of-range IDs, mandatory unknown attributes, overlarge or malformed values, duplicate attributes, and type/length mismatches.

The test path randomizes a structure, builds top-level and nested TLV data, parses it back, and compares the result against the original structure.

## Dependencies

The file depends on Linux memory allocation, random, string, once, and Ethernet address definitions. It depends on `fbnic_tlv.h` for TLV header format, type indexes, parser declarations, macros, and test IDs.

## Integration Points

- Firmware messaging code outside this listed set can use these helpers to build mailbox messages and parse completions.
- MAC sensor reads and firmware ownership/logging paths are likely consumers through firmware helper functions declared elsewhere.
- The test parser is exposed through `FBNIC_TLV_MSG_TEST` and can be included in parser tables.

## Risks

- TLV length units differ between messages and attributes, and nested attributes temporarily use message-style dword lengths. Misusing start/stop can corrupt subsequent parsing.
- Attribute validation bounds use page offsets and header sizes; off-by-one mistakes would be firmware-input memory-safety bugs.
- Signed integer extraction relies on computed shift-based sign extension from variable-length little-endian payloads.
- `fbnic_tlv_attr_get_string()` truncates with `-E2BIG` but still writes a NUL-terminated destination; callers must handle negative return values correctly.

## Test/Build Signals

- Build should cover both endian bitfield layouts through architecture builds when possible.
- Self-test coverage should call `fbnic_tlv_test_create()` and `fbnic_tlv_msg_parse()` with `FBNIC_TLV_MSG_TEST`, including nested and array attributes.
- Negative parser tests should cover duplicate IDs, unknown cannot-ignore attributes, bad string termination, zero-length value types, oversized messages, and malformed nested lengths.
