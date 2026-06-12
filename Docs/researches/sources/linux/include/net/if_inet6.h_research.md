# Research: sources/linux/include/net/if_inet6.h

## Purpose
Defines IPv6 per-interface address, multicast, anycast, statistics, and device state structures plus multicast address mapping helpers.

## Important APIs/Data Structures
`struct inet6_ifaddr` tracks an IPv6 address, lifetimes, DAD state, flags, timers/work, route, lists, privacy data, and peer address. Multicast structures include socket source lists, device multicast entries, and source filters. `struct inet6_dev` owns address lists, multicast/anycast state, locks, refcount, device config, stats, router solicitation timer state, and RA MTU. Mapping helpers convert IPv6 multicast addresses to Ethernet, ARCnet, InfiniBand, or GRE forms.

## Control Flow
Address configuration code creates and transitions `inet6_ifaddr` through DAD states, links it into `inet6_dev`, and schedules delayed work. Multicast/anycast code manages RCU lists, source filters, reports, and query timers. Mapping helpers are direct transformations used when resolving multicast link-layer destinations.

## Dependencies
Depends on SNMP stats, IPv6 types, refcounts, delayed work, RCU, netdevice tracking, neighbor parameters, and IPv6 device config types.

## Integration Points
Used by IPv6 address configuration, MLD multicast, anycast, proc/SNMP stats, neighbor discovery, router solicitation, RA processing, and device-layer multicast address programming.

## Risks
Most lists are protected by a mix of locks and RCU; incorrect traversal can race with device teardown or address deletion. Lifetimes are relative to timestamps and HZ. Link-layer multicast mappings differ by device type and can return errors for unsupported GRE address forms.

## Test/Build Signals
Signals include IPv6 address add/delete, DAD success/failure, temporary address regeneration, multicast join/leave/report behavior, anycast lifecycle, stats exposure, and multicast mapping tests for Ethernet/IB/GRE.
