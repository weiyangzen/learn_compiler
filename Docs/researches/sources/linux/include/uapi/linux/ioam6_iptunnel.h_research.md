# Research: sources/linux/include/uapi/linux/ioam6_iptunnel.h

## Purpose
Defines lightweight tunnel attributes and valid ranges for inserting IOAM6 data through IP tunnel configuration.

## Important APIs/Data Structures
This UAPI header exposes include guard `_UAPI_LINUX_IOAM6_IPTUNNEL_H`, 5 object-like macros, 0 function-like macros, 0 named struct/union declarations, 2 enum declarations. Named structures/unions: none. Enum namespaces: `<anonymous>`, `<anonymous>`. Function-like helper macros: none. Dominant constant families: `IOAM6_IPTUNNEL` (5).

Representative constants and aliases:
- `IOAM6_IPTUNNEL_MODE_MIN` = `(__IOAM6_IPTUNNEL_MODE_MIN + 1)`
- `IOAM6_IPTUNNEL_MODE_MAX` = `(__IOAM6_IPTUNNEL_MODE_MAX - 1)`
- `IOAM6_IPTUNNEL_FREQ_MIN` = `1`
- `IOAM6_IPTUNNEL_FREQ_MAX` = `1000000`
- `IOAM6_IPTUNNEL_MAX` = `(__IOAM6_IPTUNNEL_MAX - 1)`

## Control Flow
Tunnel configuration passes IOAM6_IPTUNNEL_* attributes including mode and frequency values, which kernel tunnel code validates against exported min/max values.

For compiler-facing analysis, the only direct execution-like behavior is preprocessing: include guards select one definition set, `#include` directives pull in prerequisite type/ioctl/socket definitions, and macros or enum ordinals become constants consumed by kernel and user-space code.

## Dependencies
Direct includes: none. These dependencies provide fixed-width integer types, socket address families, byte-order helpers, ioctl encoders, or neighboring protocol structures needed for the exported ABI. The report was prepared from this listed source file and its literal include list only.

## Integration Points
Lightweight tunnel infrastructure, IPv6 IOAM insertion, rtnetlink tunnel tooling, and iproute2 use this namespace.

Because this file is under `include/uapi`, its values are part of the kernel-user boundary. Consumers should treat structure layout, ioctl/netlink/socket option numbers, enum ordinals, and macro values as compatibility-sensitive.

## Risks
Mode and frequency bounds are ABI-visible; invalid frequency ranges or missing namespace/schema attributes can cause rejected routes or malformed IOAM insertion.

General UAPI risks also apply: padding and alignment must remain stable, values may be sparse or reserved for compatibility, and new constants should be appended in the correct namespace rather than renumbering existing entries.

## Test/Build Signals
IOAM6 tunnel selftests, route/lwtunnel command tests, and netlink policy checks are useful signals. Additional low-level signals are successful UAPI header export, C compilation in both kernel and user-space include contexts, and cross-architecture checks for any structures or ioctl numbers encoded by this header.
