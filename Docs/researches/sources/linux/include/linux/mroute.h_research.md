# Research: sources/linux/include/linux/mroute.h

## Purpose
`mroute.h` declares IPv4 multicast routing interfaces, option dispatch helpers, and IPv4-specific multicast forwarding cache keys.

## Important APIs/Data Structures
It provides `ip_mroute_opt()`, multicast routing socket option get/set declarations or stubs, ioctl handlers, initialization, rule-default checks, socket ioctl routing, `VIFF_STATIC`, `struct mfc_cache_cmp_arg`, `struct mfc_cache`, and `ipmr_get_route()`.

## Control Flow
When `CONFIG_IP_MROUTE` is enabled, socket options and ioctls are routed to IPv4 multicast routing code; otherwise stubs return `-ENOPROTOOPT`, `-ENOIOCTLCMD`, or no-op success. MFC entries embed the common `mr_mfc` first and add IPv4 source/group keys for hash lookup and route reporting.

## Dependencies
It depends on IPv4 address types, PIM definitions, fib rules/notifiers, UAPI multicast routing definitions, common multicast routing structures, and sockptr helpers.

## Integration Points
Used by IPv4 multicast routing, PIM/IGMP control sockets, fib rule integration, netlink route dumping, and common mroute table code.

## Risks
Feature-disabled stubs have specific return conventions that callers rely on. `struct mfc_cache` must keep `struct mr_mfc` first for casting. Source/group key comparisons must match rhashtable parameters.

## Test/Build Signals
Build with `CONFIG_IP_MROUTE` and without it. Runtime signals include MRT socket options, multicast forwarding cache updates, ioctl counters, rule lookup, and route dump behavior.
