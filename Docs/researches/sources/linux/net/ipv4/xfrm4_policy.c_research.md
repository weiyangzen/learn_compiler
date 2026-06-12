# Research: sources/linux/net/ipv4/xfrm4_policy.c

## Purpose
This file provides IPv4 address-family policy support for XFRM: destination lookup, source address selection, XFRM dst construction/destruction, PMTU/redirect forwarding, per-net dst ops initialization, and the top-level IPv4 XFRM initialization sequence.

## Important APIs/data structures
- `xfrm4_policy_afinfo` registers IPv4 policy callbacks with XFRM core.
- `xfrm4_dst_ops_template` defines IPv4 `dst_ops` for XFRM dst entries.
- `xfrm4_net_ops` initializes and destroys per-net IPv4 XFRM dst operations.
- `xfrm4_init()` initializes state, policy, protocol, and per-net support.
- Sysctl support exposes `net/ipv4/xfrm4_gc_thresh` when `CONFIG_SYSCTL` is enabled.

## Control flow
Destination lookup starts in `xfrm4_dst_lookup()`, which builds a `flowi4` from `xfrm_dst_lookup_params`, including destination, optional source, DSCP, L3 master, mark, protocol, and upper-layer info, then calls `__ip_route_output_key()`. Source selection uses the same lookup helper and returns the route-selected `fl4.saddr`.

When XFRM creates a dst, `xfrm4_fill_dst()` copies selected route attributes into the embedded `rtable`, holds the device, carries gateway/MTU/type/local flags, and adds the route to the uncached list. PMTU and redirect operations delegate to the underlying route stored in `xdst->route`. Destruction removes metrics, drops the uncached route list entry, and calls generic `xfrm_dst_destroy()`.

Per-net init copies the dst ops template into `net->xfrm.xfrm4_dst_ops`, initializes dst entry accounting, and registers the sysctl table. Exit unregisters sysctl and destroys dst accounting.

## Dependencies
The file depends on IPv4 route lookup/output, dst/rtable internals, XFRM core policy APIs, L3 master device lookup, optional sysctl registration, and per-network namespace operations.

## Integration points
`xfrm4_init()` is the family-level initializer tying together `xfrm4_state_init()`, policy afinfo registration, protocol registration from `xfrm4_protocol.c`, and pernet ops. IPv4 XFRM bundles use these callbacks for route lookup, source address derivation, blackhole routes, and dst lifecycle management.

## Risks
XFRM dsts mirror parts of an underlying route; missing a route field can cause forwarding, PMTU, gateway, or local/multicast behavior mismatches. Per-net sysctl tables duplicate the template for non-init namespaces and must free only duplicated tables. Source-address lookup returns `-EHOSTUNREACH` on route errors, so callers must distinguish routing failure from policy failure.

## Test/build signals
Build signals include `CONFIG_SYSCTL` and successful `xfrm_policy_register_afinfo`. Runtime signals include IPsec policy route lookup, source address selection, PMTU and redirect propagation, namespace creation/destruction with XFRM enabled, and presence of `net/ipv4/xfrm4_gc_thresh` sysctl when sysctls are built.
