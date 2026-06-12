# Research: sources/linux/tools/include/tools/endian.h

## Purpose

`tools/endian.h` provides host/little-endian conversion helpers for Linux tools in environments where libc endian headers vary.

## Important APIs and Data Structures

Important macros are `htole16()`, `htole32()`, `htole64()`, `le16toh()`, `le32toh()`, and `le64toh()`, selected according to host byte order.

## Control Flow

At preprocessing time the header checks byte-order macros. Little-endian hosts use identity conversions; big-endian hosts use byte-swap helpers from `<byteswap.h>`.

## Dependencies

The header includes `<byteswap.h>` and depends on compiler/libc byte-order macros such as `__BYTE_ORDER`, `__LITTLE_ENDIAN`, and `__BIG_ENDIAN`.

## Integration Points

Tools parsing little-endian kernel data, perf files, or binary records include this header for portable conversion without depending on one libc's endian API.

## Risks

Unsupported or missing byte-order macros can select no valid branch. The header only defines little-endian conversions, not the full host/big-endian matrix.

## Test and Build Signals

Signals include compile tests on little- and big-endian systems, constant conversion tests, and binary parser tests using known little-endian fixtures.
