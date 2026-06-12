# Research: sources/linux/net/netfilter/nf_conntrack_proto.c

## Purpose
This file wires IPv4, IPv6, and bridge conntrack into netfilter hook registration and provides common protocol-layer services: invalid logging, L4 protocol dispatch, confirmation hooks, `SO_ORIGINAL_DST` sockopts, per-net hook reference management, and protocol per-net initialization.

## Important APIs/Data Structures
- `nf_ct_l4proto_find()` maps L4 protocol numbers to `struct nf_conntrack_l4proto` implementations.
- `nf_confirm()` runs helpers and sequence adjustment before final conntrack confirmation.
- `ipv4_conntrack_ops` and `ipv6_conntrack_ops` install prerouting/local-out tracking plus postrouting/local-in confirmation.
- `getorigdst()` and `ipv6_getorigdst()` implement original destination socket options.
- `nf_ct_netns_get()` and `nf_ct_netns_put()` reference-count hook registration per network namespace and protocol family.
- `nf_ct_bridge_register()` and `nf_ct_bridge_unregister()` allow the bridge conntrack module to supply hook ops.

## Control Flow
Ingress hooks call `nf_conntrack_in()`. Confirmation hooks call `nf_confirm()`, which skips VRF postrouting, missing conntracks, related replies, and packets needing no helper or sequence adjustment. Otherwise it computes the transport offset for IPv4 or IPv6, invokes the assigned helper under the hook-side RCU read section, applies sequence adjustment if needed, and confirms the conntrack.

Per-net activation increments family-specific user counts under `nf_ct_proto_mutex`. The first IPv4/IPv6 user enables defrag and registers hooks. Bridge activation may request the bridge module, pins its module owner, and registers its hooks. Deactivation reverses this when counts reach zero.

## Dependencies
Dependencies include conntrack core, helper and NAT helper support, IPv4/IPv6 defrag, route/socket APIs, netfilter hook registration, bridge conntrack registration, sysctl/module parameters, and optional IPv6/SCTP/GRE support.

## Integration Points
This is a central integration layer for protocol trackers such as TCP, UDP, ICMP, ICMPv6, SCTP, GRE, and generic fallback. It also exposes symbols used by nftables, bridge conntrack, and namespace lifecycle code.

## Risks
Hook reference counting must stay balanced across success and failure paths. IPv6 extension parsing can skip helper/seqadj work when headers are unavailable or fragmented. The TCP fixup after hook enablement resets max-window tracking for established entries, so registration timing affects existing flows.

## Test/Build Signals
Build signals include optional IPv6, SCTP, GRE, bridge, and sysctl configurations. Runtime validation should cover namespace get/put balancing, `SO_ORIGINAL_DST` for IPv4/IPv6 TCP and SCTP, helper execution before confirmation, sequence-adjust drops, defrag enable failures, and bridge module load fallback.
