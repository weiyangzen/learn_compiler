# Research: sources/linux/include/uapi/linux/if_addr.h

## Purpose
This header defines rtnetlink address message formats and attributes for interface IP addresses. It supplies the base `ifaddrmsg`, address attribute IDs, address flags, cache lifetime structure, helper macros, and protocol origin constants.

## Important APIs and Data Structures
`struct ifaddrmsg` carries address family, prefix length, flags, scope, and interface index. `IFA_*` attributes describe address, local address, label, broadcast, anycast, cacheinfo, multicast, flags, route priority, target netnsid, and protocol. `struct ifa_cacheinfo` carries preferred/valid lifetimes and timestamps.

## Control Flow
User space sends or receives rtnetlink address messages containing `ifaddrmsg` followed by `IFA_*` attributes. Add/delete/dump flows parse the header first, then the route attributes via `IFA_RTA()` and `IFA_PAYLOAD()`.

## Dependencies
It includes `<linux/types.h>` and `<linux/netlink.h>`.

## Integration Points
It integrates with rtnetlink address management, `ip addr` style tools, IPv4/IPv6 address configuration, and kernel address lifetime tracking.

## Risks
Address flags can appear both in `ifaddrmsg` and `IFA_FLAGS`, so parsers must prefer full-width flag attributes when present. Lifetimes and timestamps must be interpreted carefully for temporary/deprecated/tentative addresses.

## Test and Build Signals
Build signals include rtnetlink tooling compiling. Runtime signals include address add/delete/dump messages with correct attributes, lifetime changes, DAD/tentative flags, and protocol-origin values.
