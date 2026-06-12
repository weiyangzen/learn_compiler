# Research: sources/linux/include/uapi/linux/ila.h

## Purpose
Defines the generic-netlink ABI for Identifier-Locator Addressing mappings, including locator, identifier, checksum, hook type, and direction attributes.

## Important APIs/Data Structures
This UAPI header exposes include guard `_UAPI_LINUX_ILA_H`, 6 object-like macros, 0 function-like macros, 0 named struct/union declarations, 5 enum declarations. Named structures/unions: none. Enum namespaces: `<anonymous>`, `<anonymous>`, `<anonymous>`, `<anonymous>`, `<anonymous>`. Function-like helper macros: none. Dominant constant families: `ILA` (6).

Representative constants and aliases:
- `ILA_GENL_NAME` = `"ila"`
- `ILA_GENL_VERSION` = `0x1`
- `ILA_ATTR_MAX` = `(__ILA_ATTR_MAX - 1)`
- `ILA_CMD_MAX` = `(__ILA_CMD_MAX - 1)`
- `ILA_DIR_IN` = `(1 << 0)`
- `ILA_DIR_OUT` = `(1 << 1)`

## Control Flow
User space sends ILA_CMD_* messages to ILA_GENL_NAME with ILA_ATTR_* fields to add, delete, get, or flush locator translation state.

For compiler-facing analysis, the only direct execution-like behavior is preprocessing: include guards select one definition set, `#include` directives pull in prerequisite type/ioctl/socket definitions, and macros or enum ordinals become constants consumed by kernel and user-space code.

## Dependencies
Direct includes: none. These dependencies provide fixed-width integer types, socket address families, byte-order helpers, ioctl encoders, or neighboring protocol structures needed for the exported ABI. The report was prepared from this listed source file and its literal include list only.

## Integration Points
ILA kernel module, generic netlink, IPv6 translation datapath, and iproute2 ila commands use these enums.

Because this file is under `include/uapi`, its values are part of the kernel-user boundary. Consumers should treat structure layout, ioctl/netlink/socket option numbers, enum ordinals, and macro values as compatibility-sensitive.

## Risks
Locator and identifier fields are IPv6-related binary values; direction and checksum modes must match datapath expectations.

General UAPI risks also apply: padding and alignment must remain stable, values may be sparse or reserved for compatibility, and new constants should be appended in the correct namespace rather than renumbering existing entries.

## Test/Build Signals
ILA generic-netlink tests, iproute2 command compatibility, and IPv6 translation smoke tests are relevant. Additional low-level signals are successful UAPI header export, C compilation in both kernel and user-space include contexts, and cross-architecture checks for any structures or ioctl numbers encoded by this header.
