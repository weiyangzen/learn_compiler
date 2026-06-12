# Research: sources/linux/include/uapi/linux/io_uring/query.h

## Purpose
Defines generic io_uring query headers and payloads for opcode capability, zero-copy receive, and shared completion queue information.

## Important APIs/Data Structures
This UAPI header exposes include guard `LINUX_IO_URING_QUERY_H`, 0 object-like macros, 0 function-like macros, 4 named struct/union declarations, 1 enum declarations. Named structures/unions: `io_uring_query_hdr`, `io_uring_query_opcode`, `io_uring_query_zcrx`, `io_uring_query_scq`. Enum namespaces: `<anonymous>`. Function-like helper macros: none. Dominant constant families: none.

Representative constants and aliases:
- No object-like constants are defined locally.

## Control Flow
User space submits a query with io_uring_query_hdr describing type and length, then interprets the returned payload according to the query kind.

For compiler-facing analysis, the only direct execution-like behavior is preprocessing: include guards select one definition set, `#include` directives pull in prerequisite type/ioctl/socket definitions, and macros or enum ordinals become constants consumed by kernel and user-space code.

## Dependencies
Direct includes: `<linux/types.h>`. These dependencies provide fixed-width integer types, socket address families, byte-order helpers, ioctl encoders, or neighboring protocol structures needed for the exported ABI. The report was prepared from this listed source file and its literal include list only.

## Integration Points
liburing feature discovery, io_uring setup code, zcrx users, and shared completion queue management use this query ABI.

Because this file is under `include/uapi`, its values are part of the kernel-user boundary. Consumers should treat structure layout, ioctl/netlink/socket option numbers, enum ordinals, and macro values as compatibility-sensitive.

## Risks
Length negotiation and payload type selection must be exact; older kernels may return shorter or unsupported query data.

General UAPI risks also apply: padding and alignment must remain stable, values may be sparse or reserved for compatibility, and new constants should be appended in the correct namespace rather than renumbering existing entries.

## Test/Build Signals
Feature-query tests, liburing probe compatibility, and zcrx/scq setup tests are useful signals. Additional low-level signals are successful UAPI header export, C compilation in both kernel and user-space include contexts, and cross-architecture checks for any structures or ioctl numbers encoded by this header.
