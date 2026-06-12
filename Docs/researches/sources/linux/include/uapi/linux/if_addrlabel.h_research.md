# Research: sources/linux/include/uapi/linux/if_addrlabel.h

## Purpose
This header defines rtnetlink message and attribute identifiers for IPv6 address label policy entries. Address labels influence source address selection policy.

## Important APIs and Data Structures
`struct ifaddrlblmsg` carries address family, prefix length, flags, label, and interface index. Attribute IDs include address and index fields, with `IFAL_MAX` marking the parser bound.

## Control Flow
User space sends add/delete/dump requests with an `ifaddrlblmsg` header and optional `IFAL_*` attributes. The kernel replies with the same message shape for configured address-label entries.

## Dependencies
It includes `<linux/types.h>`.

## Integration Points
It integrates with rtnetlink address-label management and `ip addrlabel` style tooling.

## Risks
The label is policy state, not an address itself. Prefix length, family, and interface index must match the intended rule, and parsers should tolerate future attributes above `IFAL_MAX`.

## Test and Build Signals
Build signals include rtnetlink tools compiling. Runtime signals include successful address-label add/delete/list operations and source-address selection behavior reflecting configured labels.
