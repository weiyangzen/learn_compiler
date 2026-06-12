# Research: sources/linux/include/linux/in6.h

## Purpose
Provides kernel IPv6 address constants and a sockaddr union large enough for IPv4 and IPv6 socket addresses.

## Important APIs/Data Structures
`struct sockaddr_inet` overlays `sockaddr`, `sockaddr_in`, and `sockaddr_in6`. Extern constants and initializer macros define any, loopback, link-local all-nodes/all-routers, interface-local all-nodes/all-routers, and site-local all-routers addresses.

Structures: `struct sockaddr_inet`.
Representative macros/constants: `IN6ADDR_ANY_INIT`, `IN6ADDR_LOOPBACK_INIT`, `IN6ADDR_LINKLOCAL_ALLNODES_INIT`, `IN6ADDR_LINKLOCAL_ALLROUTERS_INIT`, `IN6ADDR_INTERFACELOCAL_ALLNODES_INIT`, `IN6ADDR_INTERFACELOCAL_ALLROUTERS_INIT`, `IN6ADDR_SITELOCAL_ALLROUTERS_INIT`.
Representative prototypes/inlines: `sizeof(unsigned short)];`.

## Control Flow
Code uses the union when address family is runtime-selected and uses constants for comparisons, initialization, or multicast joins.

## Dependencies
- Direct includes: `uapi/linux/in6.h`.

## Integration Points
Builds on `uapi/linux/in6.h` and is used by generic socket and IPv6 networking paths.

## Risks
The union is a storage convenience, not an address-family validator. Site-local constants are legacy-sensitive, and comparisons must use full IPv6 address semantics.

## Test/Build Signals
This report was produced from header-level inspection only. Build signals to watch are compile coverage for all including drivers, configuration combinations that select the conditional stubs, section/lifetime warnings for init-only annotations where present, and ABI-facing changes to exported names, struct layouts, sysfs attributes, netlink fields, or input/IIO event codes.
