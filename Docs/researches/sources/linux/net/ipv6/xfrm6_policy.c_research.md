# Research: sources/linux/net/ipv6/xfrm6_policy.c

## Purpose
Registers IPv6-specific XFRM policy support, including route lookup, source address selection, transformed destination setup/destruction, per-net destination accounting, sysctl exposure, and aggregate IPv6 XFRM initialization/teardown.

## Important APIs/Data Structures
- `xfrm6_policy_afinfo` supplies IPv6 policy callbacks: destination ops, route lookup, source address selection, destination fill, and blackhole route.
- `xfrm6_dst_ops_template` defines XFRM IPv6 destination operations for PMTU, redirect, metrics, destroy, ifdown, local output, and GC threshold.
- `xfrm6_net_ops` creates per-network-namespace destination ops and optional sysctl.
- `xfrm6_init()` and `xfrm6_fini()` coordinate policy, state, protocol, per-net, and NAT keepalive initialization.

## Control Flow
Policy init registers IPv6 policy AF info. Per-net init copies the destination ops template into `net->xfrm.xfrm6_dst_ops`, initializes destination entry accounting, and registers `net/ipv6/xfrm6_gc_thresh` when sysctl is enabled. Route lookup constructs `flowi6` from XFRM lookup parameters, including l3mdev and mark, then calls `ip6_route_output()`. Source address selection routes first, obtains the destination inet6 device, and calls `ipv6_dev_get_saddr()`. Destination fill copies IPv6 route attributes into the XFRM destination, holds device/idev references, and places the route on the uncached list. Teardown unregisters NAT keepalive, per-net state, protocol, policy, and state registrations in reverse order.

## Dependencies
Depends on IPv6 route output, source address selection, destination cache and metrics helpers, l3mdev, XFRM policy/state/protocol subsystems, per-net operations, and optional sysctl infrastructure.

## Integration Points
This file is the top-level IPv6 XFRM coordinator for the listed XFRM files: it calls `xfrm6_state_init()`, `xfrm6_protocol_init()`, and their teardown functions. The policy AF info is consumed by the generic XFRM policy engine when resolving bundles for IPv6 traffic. The destination ops integrate with IPv6 local output, PMTU, redirects, route ifdown, and blackhole routing.

## Risks
Reference ownership for `net_device`, `inet6_dev`, uncached route lists, and destination metrics is central; leaks or premature puts can corrupt routing state. The `xfrm6_dst_ifdown()` path rewrites chained XFRM destinations to loopback idev and must handle nested destinations correctly. Initialization has multiple rollback labels; ordering mismatches can leave registered protocol/state handlers behind. A source comment explicitly says a block needs audit, flagging historical concern around copied route flags.

## Test/Build Signals
Build signal is IPv6 XFRM with optional sysctl. Runtime signals include XFRM policy route bundle creation, per-net namespace creation/destruction, `net.ipv6.xfrm6_gc_thresh` sysctl, route-device teardown while XFRM routes exist, IPv6 source address selection for policies, and clean XFRM init rollback under injected failures.
