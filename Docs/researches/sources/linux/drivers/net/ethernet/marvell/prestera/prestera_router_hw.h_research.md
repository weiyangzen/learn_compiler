# Research: sources/linux/drivers/net/ethernet/marvell/prestera/prestera_router_hw.h

## Purpose
`prestera_router_hw.h` declares the router hardware object model used by the Prestera driver. It defines the keys, cached objects, action types, and public functions that other Prestera routing code uses to create, find, update, and destroy hardware-backed router entities.

## Important APIs and Data Structures
- `struct prestera_vr` represents a refcounted virtual router keyed by kernel FIB table ID and mapped to a hardware VR ID.
- `struct prestera_rif_entry` represents a router interface keyed by `struct prestera_iface`, bound to a VR, source MAC address, and hardware RIF ID.
- `struct prestera_ip_addr` carries IPv4 or IPv6 address data and provides `PRESTERA_IP_ADDR_PLEN()` for default prefix length.
- `struct prestera_nh_neigh_key` combines nexthop IP with a RIF cookie to distinguish ARP domains.
- `struct prestera_neigh_info` is the hardware-facing neighbor payload: output interface, destination MAC, and connected state.
- `struct prestera_nh_neigh` stores a neighbor key, current hardware info, hash node, and list of nexthop groups that must be updated when the neighbor changes.
- `struct prestera_nexthop_group` stores up to `PRESTERA_NHGR_SIZE_MAX` neighbor keys, embedded neighbor-list heads, a hash node, refcount, and hardware group ID.
- `struct prestera_fib_key`, `struct prestera_fib_info`, and `struct prestera_fib_node` model a route prefix, its VR/action state, and the hashtable node.
- Public declarations cover RIF, neighbor, FIB, and router hardware init/fini operations.

## Control Flow
This header does not implement control flow, but it encodes the expected ownership graph. RIFs and FIB nodes hold references to VRs. FIB nodes of type `PRESTERA_FIB_TYPE_UC_NH` hold references to nexthop groups. Nexthop groups hold list references to neighbors, and neighbors use those lists for update fan-out.

## Dependencies
- Requires Prestera core type declarations such as `struct prestera_switch`, `struct prestera_iface`, and `enum prestera_fib_type` users from surrounding Prestera headers.
- Uses kernel types including `struct list_head`, `struct rhash_head`, `refcount_t`, `struct in6_addr`, `__be32`, and Ethernet address constants.
- Public APIs are implemented by `prestera_router_hw.c` and depend at runtime on the Prestera hardware command layer.

## Integration Points
- Higher-level Prestera router code includes this header to request RIFs, neighbor entries, and FIB offload objects.
- The neighbor and nexthop group structures provide the shared contract for route programming and neighbor update propagation.
- Hardware state consumers use `prestera_nh_neigh_util_hw_state()` to infer whether a neighbor is active through any referencing hardware group.

## Risks
- `PRESTERA_NHGR_SIZE_MAX` fixes nexthop group size at four; callers must truncate or reject larger ECMP sets elsewhere.
- The `void *rif` field in `prestera_nh_neigh_key` is a cookie rather than a typed object, so key correctness depends on external lifetime discipline.
- IPv6 is represented in the data structures, but the paired C implementation programs IPv4 LPM fields, so IPv6 support should not be assumed from the header alone.
- Several comments describe obsolete or intermediate fields, making the intended long-term object boundary less clear.

## Test and Build Signals
- Header build health is shown by successful compilation of Prestera router, ACL, and route-manager users without incomplete type or layout errors.
- ABI-sensitive tests should verify that keys used in rhashtables are fully initialized before lookup or insertion.
- Runtime tests should validate object sharing: duplicate VRs, duplicate neighbors, and duplicate nexthop groups should reuse existing structures and release them cleanly.
