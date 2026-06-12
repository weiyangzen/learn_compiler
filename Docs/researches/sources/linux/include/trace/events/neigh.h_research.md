# Research: sources/linux/include/trace/events/neigh.h

## Purpose
Defines the `neigh` trace system for neighbour table creation, update, timer, event-send, and cleanup paths across IPv4 and optionally IPv6.

## Important APIs/Data Structures
`neigh_create`, `neigh_update`, and the `neigh__update` event class drive `neigh_update_done`, `neigh_timer_handler`, `neigh_event_send_done`, `neigh_event_send_dead`, and `neigh_cleanup_and_release`. Important structures are `struct neighbour`, `struct net_device`, and optional IPv6 address buffers.

## Control Flow
Trace call sites pass neighbour objects and status/flag values. Assignments capture device name, table family, protocol address bytes, hardware address, NUD state, flags, and update result. IPv6 fields are populated only when IPv6 support is enabled.

## Dependencies
Includes `linux/skbuff.h`, `linux/netdevice.h`, `linux/tracepoint.h`, and `net/neighbour.h`; uses `IS_ENABLED(CONFIG_IPV6)` guards for IPv6 address formatting.

## Integration Points
Neighbour discovery and ARP/ND paths emit `neigh:*` events to diagnose entry creation, state transitions, failed sends, timers, and release paths. The traces integrate with networking debug workflows for reachability and L2 resolution.

## Risks
Address formatting depends on address family and compile-time IPv6 support. Hardware/protocol address buffers must be valid at trace time. High churn neighbour tables can produce many events.

## Test/Build Signals
Build validation covers IPv4-only and IPv6-enabled configurations. Runtime signals include neighbour state transitions with device names and readable protocol addresses while pinging or otherwise resolving peers.
