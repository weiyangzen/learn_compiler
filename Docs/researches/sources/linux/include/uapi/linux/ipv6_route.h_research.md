# Research: sources/linux/include/uapi/linux/ipv6_route.h

## Purpose
`ipv6_route.h` defines IPv6 route flags, route-message structure layout, route notification message codes, and priority constants used by IPv6 routing configuration.

## Important APIs/Data Structures
The central structure is `struct in6_rtmsg`, which contains destination, source, gateway, type, prefix lengths, metric, info flags, and interface index. Flags include default, address-conf, prefix route, anycast, route-info, cache, flow, policy, preference encoding, per-CPU, local, and expiration markers. Message codes include new/delete device and route notifications.

## Control Flow
User space fills an `in6_rtmsg` to add, delete, or inspect IPv6 routes through route ioctls or compatibility paths. Kernel routing code returns flags indicating route origin, cache/local status, expiration, and preference.

## Dependencies
The header includes `<linux/types.h>` and `<linux/in6.h>` for IPv6 address types.

## Integration Points
It integrates with IPv6 route management, neighbor discovery learned routes, router-advertisement route information, policy routing, and user tools that still consume `in6_rtmsg`.

## Risks
Several flags are read-only or deprecated; user space should not assume all bits are settable. Preference bits are encoded by shifting into the flag word, so masks must be used correctly. Metrics and prefix lengths must match the intended route scope.

## Test/Build Signals
Build checks should validate `struct in6_rtmsg` consumers. Runtime signals include adding a user-priority IPv6 route, observing address-conf/default flags from RA-derived routes, and verifying route deletion messages.
