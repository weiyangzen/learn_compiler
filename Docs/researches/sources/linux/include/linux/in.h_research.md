# Research: sources/linux/include/linux/in.h

## Purpose
Adds kernel-side IPv4 helper predicates and protocol port-offset logic on top of the UAPI IPv4 definitions.

## Important APIs/Data Structures
`proto_ports_offset()` returns where transport ports or SPI fields start for selected protocols. Inline predicates classify IPv4 addresses as loopback, multicast, local multicast, limited broadcast, all-snoopers, zeronet, RFC3330 private/link-local/6to4/test ranges.

Representative prototypes/inlines: `return (addr & htonl(0xff000000)) == htonl(0x7f000000);`; `return (addr & htonl(0xf0000000)) == htonl(0xe0000000);`; `return (addr & htonl(0xffffff00)) == htonl(0xe0000000);`; `return addr == htonl(INADDR_BROADCAST);`; `return addr == htonl(INADDR_ALLSNOOPERS_GROUP);`; `return (addr == 0);`; `return (addr & htonl(0xff000000)) == htonl(0x0a000000);`; `return (addr & htonl(0xfff00000)) == htonl(0xac100000);`; `return (addr & htonl(0xffff0000)) == htonl(0xc0a80000);`; `return (addr & htonl(0xffff0000)) == htonl(0xa9fe0000);`.

## Control Flow
Network code calls these helpers while parsing packets, validating routes, or applying address policy; each helper masks big-endian IPv4 addresses with `htonl()` constants.

## Dependencies
- Direct includes: `linux/errno.h`, `uapi/linux/in.h`.

## Integration Points
Included by IPv4 stack code needing UAPI constants plus fast inline address classification.

## Risks
Inputs must be `__be32` network-order addresses. Passing host-order values silently returns wrong classifications.

## Test/Build Signals
This report was produced from header-level inspection only. Build signals to watch are compile coverage for all including drivers, configuration combinations that select the conditional stubs, section/lifetime warnings for init-only annotations where present, and ABI-facing changes to exported names, struct layouts, sysfs attributes, netlink fields, or input/IIO event codes.
