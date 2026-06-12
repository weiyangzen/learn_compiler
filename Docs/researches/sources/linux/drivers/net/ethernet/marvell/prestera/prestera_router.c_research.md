# Research: sources/linux/drivers/net/ethernet/marvell/prestera/prestera_router.c

## Purpose

This file connects Linux IPv4 routing and neighbour state to Prestera router hardware state. It tracks kernel FIB entries and neighbours in rhashtable caches, creates/removes RIFs for routed Prestera ports, translates FIB routes into Prestera FIB nodes and next-hop groups, propagates neighbour reachability and MAC changes into hardware, and marks kernel routes/neighbours as offloaded or trapped.

## Important APIs and Data Structures

- `struct prestera_kern_neigh_cache_key` keys neighbour cache entries by Prestera IP address and netdev.
- `struct prestera_kern_neigh_cache` tracks neighbour kernel presence, direct-route reachability, prepared `prestera_neigh_info`, and dependent FIB cache entries.
- `struct prestera_kern_fib_cache_key` keys FIB cache entries by destination, prefix length, and original kernel table ID.
- `struct prestera_kern_fib_cache` stores copied FIB notifier info, derived Prestera LPM information, attached neighbour cache heads, and reachability state.
- Rhashtable params `__prestera_kern_neigh_cache_ht_params` and `__prestera_kern_fib_cache_ht_params` define cache lookup layout.
- `prestera_router_init()` allocates router state, initializes router hardware library, rhashtables, NH hardware-state cache, delayed neighbour work, and kernel notifiers.
- `prestera_router_fini()` unregisters notifiers, drains work, aborts arbiter state, destroys caches, and releases router hardware state.
- `prestera_k_arb_fib_evt()` handles kernel FIB replace/delete events and applies/removes hardware FIB nodes.
- `prestera_k_arb_n_evt()` handles neighbour updates and applies neighbour-derived hardware changes.

## Control Flow

Initialization allocates `sw->router`, initializes lower router hardware support, creates FIB and neighbour rhashtables, allocates a hardware next-hop-state bitmap cache sized from firmware switch init data, starts delayed neighbour polling, and registers inet address validator, inet address, netevent, and FIB notifiers.

Inet address validation handles the first IPv4 address added to a standalone Prestera routed port. It rejects multicast addresses and invalid RIF MAC prefixes, then creates a RIF with an interface key built from the port's hardware device and port numbers. Address removal destroys the RIF when the last IPv4 address leaves the device.

FIB notifier callbacks accept IPv4 route replace/delete events, clone the FIB info into work, and process it under RTNL on the ordered Prestera workqueue. The arbiter removes any old cache/hardware state for the route, handles overlap between local and main tables, optionally creates a new FIB cache, attaches next-hop neighbour caches for route next hops, calculates LPM info, creates/destroys Prestera FIB nodes, and updates kernel route offload/trap/failure flags.

Neighbour events clone the kernel neighbour, run under RTNL, create or find a neighbour cache, refresh whether the neighbour is reachable through a direct route, read valid neighbour MAC/interface state from the kernel ARP table, update neighbour LPM state for host routes, update the Prestera next-hop neighbour object when needed, and update kernel neighbour/nexthop offload flags.

The delayed neighbour work periodically walks cached neighbours, checks hardware next-hop activity via router hardware helpers, and triggers kernel neighbour resolution when hardware indicates use of a neighbour that is absent or stale.

Teardown unregisters notifiers, cancels delayed work, drains queued work, aborts all arbiter caches while clearing kernel offload flags, frees the hardware-state cache, destroys rhashtables, finalizes router hardware support, and clears `sw->router`.

## Dependencies

The file depends on Linux IPv4 FIB, neighbour/ARP, nexthop, netevent, inet address notifier, VLAN, macvlan, switchdev, rhashtable, and RTNL APIs. Prestera dependencies come from `prestera.h` and `prestera_router_hw.h`, including RIF, FIB node, next-hop group, next-hop neighbour, interface, and router hardware helpers.

## Integration Points

- Initialized and finalized by `prestera_main.c` as part of switch lifecycle.
- Uses hardware routing abstractions from `prestera_router_hw.h` and firmware APIs behind that layer.
- Uses main-driver helpers such as `prestera_netdev_check()`, `prestera_is_valid_mac_addr()`, and port private data.
- Queues FIB and neighbour work through the main driver's ordered workqueue helpers.
- Updates kernel-visible offload flags through FIB and neighbour APIs.
- Interacts with L3 master table IDs and maps some kernel tables to the Prestera default VR through `prestera_fix_tb_id()`.

## Risks

- The implementation is effectively IPv4-only in active paths. IPv6 helper branches exist in several utilities, but FIB notifier processing rejects non-IPv4 events and neighbour conversion returns `-ENOENT` for non-IPv4.
- Several TODOs note incomplete kernel rule/table handling, IPv6, VLAN egress, and direct-route/table overlap logic.
- `prestera_kern_fib_cache_create()` stores IPv4 `fib_entry_notifier_info`; destructors call `fib_info_put()` on IPv4 state, so extending active IPv6 support requires different ownership handling.
- `prestera_util_kern_get_route()` ignores the supplied table ID and uses `fib_lookup()` over `init_net` without explicit table traversal.
- Neighbour LPM creation for /32 direct routes is complex and can conflict with normal FIB nodes if reachability and overlap state are wrong.
- `PRESTERA_IMPLICITY_RESOLVE_DEAD_NEIGH` changes neighbour probing behavior at compile time.
- Teardown depends on unregistering notifiers, cancelling delayed work, and draining queued work before destroying caches.

## Test and Build Signals

- Build signal is successful compilation against kernel FIB, neighbour, rhashtable, and Prestera router hardware APIs.
- Runtime tests should add/remove IPv4 addresses on standalone Prestera ports and verify RIF creation/destruction.
- Route tests should add/delete direct routes, /32 direct routes, unicast next-hop routes, blackhole routes, local/trap routes, and overlapping local/main table entries.
- Neighbour tests should exercise ARP resolution, neighbour invalidation, MAC update, and hardware-triggered neighbour probing.
- Kernel-visible validation should check `RTNH_F_OFFLOAD`, `RTNH_F_TRAP`, FIB alias offload flags, and `NTF_OFFLOADED` on neighbours.
- Teardown tests should remove the module or device while route/neighbour work is queued and confirm work drains without use-after-free or stale offload flags.
