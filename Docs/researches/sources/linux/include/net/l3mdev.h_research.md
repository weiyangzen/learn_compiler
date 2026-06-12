# Research: sources/linux/include/net/l3mdev.h

## Purpose
This header defines the Layer-3 master-device API used by VRF-style devices. It provides operations and helpers for FIB table selection, fib-rule matching, receive/output hooks, master-device lookup, and IPv6 link-scope lookups.

## Important APIs and Data Structures
`enum l3mdev_type` currently identifies VRF devices. `lookup_by_table_id_t` maps a FIB table ID to an interface index. `struct l3mdev_ops` supplies `l3mdev_fib_table()`, `l3mdev_l3_rcv()`, `l3mdev_l3_out()`, and IPv6 `l3mdev_link_scope_lookup()`. Public helpers include table lookup registration, `l3mdev_ifindex_lookup_by_table_id()`, `l3mdev_fib_rule_match()`, `l3mdev_update_flow()`, master ifindex/device helpers, `l3mdev_fib_table()`, `netif_index_is_l3_master()`, and protocol wrappers for IP/IP6 receive and output.

## Control Flow
Routing code updates flow keys with l3mdev context, fib rules test `flowi_l3mdev` and `FLOWI_FLAG_L3MDEV_OIF`, and route lookup uses the master's FIB table. Receive paths call `l3mdev_l3_rcv()` when the skb device is an L3 slave, L3 master, or has an L3 RX handler. Output paths use the skb dst device, find the L3 master under RCU, and invoke the master's output hook if present.

## Dependencies
The header depends on dst entries, fib rules, netdevice L3 master/slave predicates, RCU device lookup, sockets/skbs, and IPv6 flow state. The operational implementation is compiled under `CONFIG_NET_L3_MASTER_DEV`; otherwise stubs return pass-through behavior or unsupported errors.

## Integration Points
VRF devices, IPv4 and IPv6 FIB rules, tunnel flow initialization, IPv6 link-local/multicast route lookup, receive/input hooks, and output hooks use this header to preserve routing-domain semantics. `ip_fib.h`, `ip6_route.h`, and tunnel helpers call into these functions.

## Risks
Most master-device lookups require RCU protection; using returned pointers after the read-side section is unsafe. Disabled `CONFIG_NET_L3_MASTER_DEV` changes semantics to pass-through stubs, so code must tolerate zero table IDs and no hooks. Incorrect `FLOWI_FLAG_L3MDEV_OIF` handling can match input rules as output rules or vice versa.

## Test and Build Signals
Signals include VRF device builds, FIB rules with l3mdev selectors, IPv4/IPv6 route lookup inside VRFs, link-local IPv6 lookup, receive/output hook invocation, tunnel flow initialization with VRF-bound underlay devices, and disabled-config stub builds.
