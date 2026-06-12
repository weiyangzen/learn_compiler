# Research: sources/linux/include/uapi/linux/in.h

## Purpose
Defines core IPv4 socket ABI constants, protocol numbers, socket options, multicast request structures, in_addr, sockaddr_in, and address classification macros.

## Important APIs/Data Structures
This UAPI header exposes include guard `_UAPI_LINUX_IN_H`, 116 object-like macros, 11 function-like macros, 10 named struct/union declarations, 1 enum declarations. Named structures/unions: `in_addr`, `ip_mreq`, `ip_mreqn`, `ip_mreq_source`, `ip_msfilter`, `group_req`, `group_source_req`, `group_filter`, `in_pktinfo`, `sockaddr_in`. Enum namespaces: `<anonymous>`. Function-like helper macros: `IP_MSFILTER_SIZE(numsrc)`, `GROUP_FILTER_SIZE(numsrc)`, `IN_CLASSA(a)`, `IN_CLASSB(a)`, `IN_CLASSC(a)`, `IN_CLASSD(a)`, `IN_MULTICAST(a)`, `IN_BADCLASS(a)`, `IN_EXPERIMENTAL(a)`, `IN_CLASSE(a)`, `IN_LOOPBACK(a)`. Dominant constant families: `IPPROTO` (30), `INADDR` (10), `MCAST` (9), `IP_PMTUDISC` (6), `IP_MULTICAST` (4), `IN_CLASSA` (4), `IN_CLASSB` (4), `IN_CLASSC` (3).

Representative constants and aliases:
- `IPPROTO_IP` = `IPPROTO_IP`
- `IPPROTO_ICMP` = `IPPROTO_ICMP`
- `IPPROTO_IGMP` = `IPPROTO_IGMP`
- `IPPROTO_IPIP` = `IPPROTO_IPIP`
- `IPPROTO_TCP` = `IPPROTO_TCP`
- `IPPROTO_MPTCP` = `IPPROTO_MPTCP`
- `IP_PMTUDISC_DONT` = `0`
- `IP_DEFAULT_MULTICAST_TTL` = `1`
- `INADDR_UNSPEC_GROUP` = `0xe0000000U`
- `INADDR_ALLHOSTS_GROUP` = `0xe0000001U`
- `INADDR_ALLRTRS_GROUP` = `0xe0000002U`
- `INADDR_ALLSNOOPERS_GROUP` = `0xe000006aU`
- `INADDR_MAX_LOCAL_GROUP` = `0xe00000ffU`
- `IPPROTO_EGP` = `IPPROTO_EGP`

## Control Flow
Applications pass these constants and structures into socket(), bind(), setsockopt(), getsockopt(), sendmsg ancillary data, and multicast membership operations.

For compiler-facing analysis, the only direct execution-like behavior is preprocessing: include guards select one definition set, `#include` directives pull in prerequisite type/ioctl/socket definitions, and macros or enum ordinals become constants consumed by kernel and user-space code.

## Dependencies
Direct includes: `<linux/types.h>`, `<linux/stddef.h>`, `<linux/libc-compat.h>`, `<linux/socket.h>`, `<asm/byteorder.h>`. These dependencies provide fixed-width integer types, socket address families, byte-order helpers, ioctl encoders, or neighboring protocol structures needed for the exported ABI. The report was prepared from this listed source file and its literal include list only.

## Integration Points
The whole IPv4 socket stack, libc compatibility wrappers, protocol modules, multicast routing, and network tools depend on this header.

Because this file is under `include/uapi`, its values are part of the kernel-user boundary. Consumers should treat structure layout, ioctl/netlink/socket option numbers, enum ordinals, and macro values as compatibility-sensitive.

## Risks
libc compatibility conditionals, byte order, socket option values, and structure layout are ABI-critical across architectures.

General UAPI risks also apply: padding and alignment must remain stable, values may be sparse or reserved for compatibility, and new constants should be appended in the correct namespace rather than renumbering existing entries.

## Test/Build Signals
UAPI header builds, libc compatibility builds, IPv4 socket selftests, multicast option tests, and cross-arch structure layout checks are key signals. Additional low-level signals are successful UAPI header export, C compilation in both kernel and user-space include contexts, and cross-architecture checks for any structures or ioctl numbers encoded by this header.
