# Research: sources/linux/include/uapi/linux/netdevice.h

## Purpose
This header defines low-level netdevice flag constants, name assignment types, network-device group IDs, and GSO/GRO feature bits exported to user space. The leading source comment describes: INET An implementation of the TCP/IP protocol suite for the LINUX operating system. INET is implemented using the BSD Socket interface as the means of communication with the user level. Definitions for the Interfaces handler. Version: @(#)d.

## Important APIs/Data Structures
Anonymous enum constants include `IF_PORT_UNKNOWN`, `IF_PORT_10BASE2`, `IF_PORT_10BASET`, `IF_PORT_AUI`, `IF_PORT_100BASET`, `IF_PORT_100BASETX`. The header exports 11 object-like macros and 0 function-like helper macros; dominant macro families are `NET_NAME` (5), `NET_ADDR` (4), `INIT_NETDEV` (1), `MAX_ADDR` (1). Representative macros: `MAX_ADDR_LEN` = `32`, `INIT_NETDEV_GROUP` = `0`, `NET_NAME_UNKNOWN` = `0`, `NET_NAME_ENUM` = `1`, `NET_NAME_PREDICTABLE` = `2`, `NET_NAME_USER` = `3`, `NET_NAME_RENAMED` = `4`, `NET_ADDR_PERM` = `0`, `NET_ADDR_RANDOM` = `1`, `NET_ADDR_STOLEN` = `2`, plus 1 more.

## Control Flow
There is no local executable control flow. Runtime behavior is driven by user space selecting commands, attributes, flags, states, or verdicts from this header and serializing them into socket options, rtnetlink, generic-netlink, or netfilter messages handled elsewhere.

## Dependencies
It includes `<linux/if.h>`, `<linux/if_ether.h>`, `<linux/if_packet.h>`, `<linux/if_link.h>`. Its semantic dependencies are the kernel subsystem and user-space tooling that agree on the exact numeric constants, struct sizes, and reserved-field rules declared here.

## Integration Points
Integration points include rtnetlink, generic netlink, socket options, networking tools, and kernel protocol modules that serialize these attributes across the user/kernel ABI. For compiler or binding research, this file should be treated as a user/kernel ABI contract: names are documentation, but numeric values, field order, alignment, and ioctl/netlink encodings are the compatibility surface.

## Risks
Netlink enum numbering is append-only in practice; changing attribute IDs, policy expectations, or multicast group names can break iproute2 and other tools. Reserved fields and flags should remain zeroed or feature-gated as documented by the owning subsystem, and translators should preserve aliases rather than deduplicating them blindly.

## Test/Build Signals
Header-level build signals are successful preprocessing and compilation of C files that include this UAPI header with `__u*`/`__s*` types resolved by its includes. Practical signals include networking selftests or tool builds that exercise these constants through netlink/socket APIs, plus kernel builds of the matching protocol module. This work item's report artifact is `Docs/researches/sources/linux/include/uapi/linux/netdevice.h_research.md`; no checklist state is modified.
