# Research: sources/linux/include/uapi/linux/in_route.h

## Purpose
Defines IPv4 route cache/route result flags and a helper to extract TOS routing bits.

## Important APIs/Data Structures
This UAPI header exposes include guard `_LINUX_IN_ROUTE_H`, 18 object-like macros, 1 function-like macros, 0 named struct/union declarations, 0 enum declarations. Named structures/unions: none. Enum namespaces: none. Function-like helper macros: `RT_TOS(tos)`. Dominant constant families: `RTCF` (18).

Representative constants and aliases:
- `RTCF_DEAD` = `RTNH_F_DEAD`
- `RTCF_ONLINK` = `RTNH_F_ONLINK`
- `RTCF_NOPMTUDISC` = `RTM_F_NOPMTUDISC`
- `RTCF_NOTIFY` = `0x00010000`
- `RTCF_DIRECTDST` = `0x00020000`
- `RTCF_SNAT` = `0x00800000`
- `RTCF_BROADCAST` = `0x10000000`
- `RTCF_MULTICAST` = `0x20000000`
- `RTCF_REJECT` = `0x40000000`
- `RTCF_LOCAL` = `0x80000000`
- `RTCF_NAT` = `(RTCF_DNAT|RTCF_SNAT)`
- `RTCF_REDIRECTED` = `0x00040000`
- `RTCF_TPROXY` = `0x00080000`
- `RTCF_FAST` = `0x00200000`

## Control Flow
Routing code and user-visible route metadata tag routes with RTCF_* bits; RT_TOS masks the service-class portion of TOS.

For compiler-facing analysis, the only direct execution-like behavior is preprocessing: include guards select one definition set, `#include` directives pull in prerequisite type/ioctl/socket definitions, and macros or enum ordinals become constants consumed by kernel and user-space code.

## Dependencies
Direct includes: none. These dependencies provide fixed-width integer types, socket address families, byte-order helpers, ioctl encoders, or neighboring protocol structures needed for the exported ABI. The report was prepared from this listed source file and its literal include list only.

## Integration Points
IPv4 routing, route diagnostics, netlink route reporting, and legacy route consumers use these values.

Because this file is under `include/uapi`, its values are part of the kernel-user boundary. Consumers should treat structure layout, ioctl/netlink/socket option numbers, enum ordinals, and macro values as compatibility-sensitive.

## Risks
Some flags represent internal route state while still visible through UAPI; consumers should not assume all combinations are valid.

General UAPI risks also apply: padding and alignment must remain stable, values may be sparse or reserved for compatibility, and new constants should be appended in the correct namespace rather than renumbering existing entries.

## Test/Build Signals
IPv4 route selftests, route dump compatibility, and compile checks are relevant. Additional low-level signals are successful UAPI header export, C compilation in both kernel and user-space include contexts, and cross-architecture checks for any structures or ioctl numbers encoded by this header.
