# Research: sources/linux/include/uapi/linux/ioam6.h

## Purpose
Defines IPv6 IOAM option header layouts, trace header fields, default unavailable values, type constants, and maximum trace data size.

## Important APIs/Data Structures
This UAPI header exposes include guard `_UAPI_LINUX_IOAM6_H`, 9 object-like macros, 0 function-like macros, 2 named struct/union declarations, 0 enum declarations. Named structures/unions: `ioam6_hdr`, `ioam6_trace_hdr`. Enum namespaces: none. Function-like helper macros: none. Dominant constant families: `IOAM6_DEFAULT` (4), `IOAM6_U16` (1), `IOAM6_U32` (1), `IOAM6_U64` (1), `IOAM6_TYPE` (1), `IOAM6_TRACE` (1).

Representative constants and aliases:
- `IOAM6_U16_UNAVAILABLE` = `U16_MAX`
- `IOAM6_U32_UNAVAILABLE` = `U32_MAX`
- `IOAM6_U64_UNAVAILABLE` = `U64_MAX`
- `IOAM6_DEFAULT_ID` = `(IOAM6_U32_UNAVAILABLE >> 8)`
- `IOAM6_DEFAULT_ID_WIDE` = `(IOAM6_U64_UNAVAILABLE >> 8)`
- `IOAM6_DEFAULT_IF_ID` = `IOAM6_U16_UNAVAILABLE`
- `IOAM6_DEFAULT_IF_ID_WIDE` = `IOAM6_U32_UNAVAILABLE`
- `IOAM6_TYPE_PREALLOC` = `0`
- `IOAM6_TRACE_DATA_SIZE_MAX` = `244`

## Control Flow
IPv6 IOAM code encodes or decodes ioam6_hdr and ioam6_trace_hdr fields while processing hop-by-hop options and trace data.

For compiler-facing analysis, the only direct execution-like behavior is preprocessing: include guards select one definition set, `#include` directives pull in prerequisite type/ioctl/socket definitions, and macros or enum ordinals become constants consumed by kernel and user-space code.

## Dependencies
Direct includes: `<asm/byteorder.h>`, `<linux/types.h>`. These dependencies provide fixed-width integer types, socket address families, byte-order helpers, ioctl encoders, or neighboring protocol structures needed for the exported ABI. The report was prepared from this listed source file and its literal include list only.

## Integration Points
IOAM6 kernel support, IPv6 extension-header handling, iproute2 IOAM commands, and packet analyzers share these definitions.

Because this file is under `include/uapi`, its values are part of the kernel-user boundary. Consumers should treat structure layout, ioctl/netlink/socket option numbers, enum ordinals, and macro values as compatibility-sensitive.

## Risks
Bitfields depend on byte order and trace data is variable-sized; bounds and unavailable sentinel values must be handled consistently.

General UAPI risks also apply: padding and alignment must remain stable, values may be sparse or reserved for compatibility, and new constants should be appended in the correct namespace rather than renumbering existing entries.

## Test/Build Signals
IOAM6 selftests, packet encoding/decoding tests, endian builds, and trace-size validation are useful signals. Additional low-level signals are successful UAPI header export, C compilation in both kernel and user-space include contexts, and cross-architecture checks for any structures or ioctl numbers encoded by this header.
