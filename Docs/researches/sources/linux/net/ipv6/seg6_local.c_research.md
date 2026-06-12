# Research: sources/linux/net/ipv6/seg6_local.c

## Purpose

`seg6_local.c` implements SRv6 local SID lightweight tunnel behaviors for IPv6 routes. It parses `SEG6_LOCAL_*` netlink attributes into `lwtunnel_state`, executes endpoint, cross-connect, decapsulation, table/VRF lookup, SRH insertion/encapsulation, BPF, counter, and flavor variants, and registers the `LWTUNNEL_ENCAP_SEG6_LOCAL` operations.

## Important APIs/Data Structures

- `struct seg6_local_lwt` stores the selected action, SRH template, nexthops, table/VRF data, BPF program, flavor state, counters, headroom, descriptor, and parsed optional attributes.
- `struct seg6_action_desc` maps a `SEG6_LOCAL_ACTION_*` value to required attributes, optional attributes, input handler, static headroom, and optional build/destroy callbacks.
- `seg6_action_table[]` defines supported behaviors: `End`, `End.X`, `End.T`, `End.DX2`, `End.DX6`, `End.DX4`, `End.DT4`, `End.DT6`, `End.DT46`, `End.B6`, `End.B6.Encaps`, and `End.BPF`.
- `struct seg6_action_param` and `seg6_action_params[]` provide parse, put, compare, and destroy callbacks for each netlink attribute.
- `struct seg6_flavors_info` tracks RFC8986 flavor operations, including PSP and NEXT-C-SID locator block/function lengths.
- `struct pcpu_seg6_local_counters` and `struct seg6_local_counters` implement optional per-CPU packet, byte, and error counters.
- Exported/internal entry points include `seg6_lookup_nexthop()`, `seg6_bpf_has_valid_srh()`, `seg6_local_init()`, and `seg6_local_exit()`.

## Control Flow

Route creation enters `seg6_local_build_state()`, which validates the address family, parses nested netlink attributes, allocates a lightweight tunnel state, selects an action descriptor through `parse_nla_action()`, parses required and optional attributes, runs action-specific build hooks such as End.DT VRF validation, and publishes the state with input redirect flags and accumulated headroom.

Packet input enters `seg6_local_input()`, rejects non-IPv6 packets, optionally runs the lwtunnel netfilter local-in hook, and calls `seg6_local_input_core()`. The core resolves `seg6_local_lwt` from the original destination lwtstate, dispatches to the descriptor input function, then updates optional counters based on return status and original packet length.

Endpoint actions validate SRH and optional HMAC with `get_and_validate_srh()`, decrement `segments_left` via `advance_nextseg()`, rewrite the IPv6 destination address, route with `seg6_lookup_nexthop()` or `seg6_lookup_any_nexthop()`, and pass the skb to `dst_input()`. NEXT-C-SID flavors shift the destination argument field until it becomes zero, then fall back to normal End or End.X processing. RFC8986 PSP flavor selection uses `seg6_get_srh_pktinfo()`, `seg6_local_flv8986_act_lookup()`, and `seg6_pop_srh()` to remove the SRH at the penultimate segment.

Decapsulation actions call `decap_and_validate()` to require no active outer SRH, find the requested inner protocol, pull the outer headers, reset network/transport headers, and clear tunnel offload state. End.DX2 forwards an inner Ethernet frame to a configured output interface. End.DX6 and End.DX4 route inner IPv6/IPv4 packets, optionally through lwtunnel prerouting netfilter hooks. End.DT4, End.DT6, and End.DT46 route decapsulated packets through VRF-backed table handling when `CONFIG_NET_L3_MASTER_DEV` is available, with legacy End.DT6 table mode retained.

End.B6 inserts an SRH inline; End.B6.Encaps advances the current SRH, marks encapsulation, and creates an outer IPv6/SRH wrapper. End.BPF advances the active segment, exposes the SRH through a per-CPU `seg6_bpf_srh_state` guarded by `local_lock_nested_bh()`, runs a `BPF_PROG_TYPE_LWT_SEG6LOCAL` program, validates BPF-mutated SRH state, and either routes or redirects.

Serialization, sizing, comparison, and teardown flow through `seg6_local_fill_encap()`, `seg6_local_get_encap_size()`, `seg6_local_cmp_encap()`, `seg6_local_destroy_state()`, and the per-attribute callbacks. Initialization uses `BUILD_BUG_ON()` checks for attribute/flavor bit widths and NEXT-C-SID defaults before registering `seg6_local_ops`.

## Dependencies

The file depends on IPv6 routing and FIB tables, lightweight tunnel infrastructure, Segment Routing Header helpers, netlink attribute parsing, BPF LWT programs, netfilter lwtunnel hooks, per-CPU u64 stats, optional SRH HMAC validation, optional VRF/L3 master device support, IP tunnel offload helpers, and Ethernet device checks for End.DX2.

## Integration Points

Routes using `LWTUNNEL_ENCAP_SEG6_LOCAL` use this file as their input action engine. Userspace route configuration reaches it through netlink `SEG6_LOCAL_*` attributes. End.DT behaviors integrate with VRF table lookup and `l3mdev_l3_rcv()`. End.BPF integrates with BPF helpers that mutate SRH state. Decapsulation paths re-enter normal IPv4/IPv6 routing through `dst_input()` or `ip_route_input()`, and optional netfilter hooks expose inner packets to prerouting/local-in policy.

## Risks

SRH mutation is pointer-sensitive: `seg6_pop_srh()` must preserve network, MAC, transport header, checksum, and extension-header nexthdr consistency after writable skb expansion. Netlink parse failure must destroy only already-acquired resources; descriptor required and optional masks must remain disjoint to avoid double-free. VRF End.DT behavior depends on strict VRF table association and namespace matching. BPF execution relies on per-CPU state validity and local BH locking, especially on PREEMPT_RT. Flavor bitmask expansion can overflow table/index assumptions if build-time checks are bypassed. Decap paths must reject active SRHs and malformed inner headers to avoid routing spoofed or inconsistent packets.

## Test/Build Signals

Build signals include configurations with and without `CONFIG_IPV6_SEG6_HMAC`, `CONFIG_NET_L3_MASTER_DEV`, and BPF support, plus the `BUILD_BUG_ON()` checks in `seg6_local_init()`. Runtime tests should cover route netlink add/dump/compare/delete for each action, required versus optional attribute errors, SRH HMAC validation, NEXT-C-SID length validation, PSP SRH removal, End.DX4/DX6 decap routing, End.DT VRF strict-mode failures and successes, End.BPF return values, counter increments, and netfilter lwtunnel hook paths.
