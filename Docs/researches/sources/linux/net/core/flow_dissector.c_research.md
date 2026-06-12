# Research: sources/linux/net/core/flow_dissector.c

## Purpose
`flow_dissector.c` extracts normalized packet flow keys from an `sk_buff` or raw packet buffer. It is a central classifier helper for hashing, packet steering, BPF flow dissectors, tunnel-aware parsing, and consumers that need protocol, address, port, VLAN, encapsulation, MPLS, ARP, PPPoE, ICMP, IPsec, L2TPv3, and metadata keys without duplicating header parsing.

## Important APIs/Data Structures
Important exported APIs include `skb_flow_dissector_init()`, `__skb_flow_dissect()`, `skb_flow_get_ports()`, `skb_flow_get_icmp_tci()`, `skb_flow_dissect_meta()`, `skb_flow_dissect_ct()`, `skb_flow_dissect_tunnel_info()`, `skb_flow_dissect_hash()`, `flow_get_u32_src()`, `flow_get_u32_dst()`, `flow_hash_from_keys()`, `flow_hash_from_keys_seed()`, `make_flow_keys_digest()`, `__skb_get_hash_symmetric_net()`, `__skb_get_hash_net()`, `skb_get_hash_perturb()`, and `__get_hash_from_flowi6()`. The default exported dissectors are `flow_keys_dissector` and `flow_keys_basic_dissector`.

The main data structures are `struct flow_dissector`, the key offset table supplied by `struct flow_dissector_key`, `struct flow_keys`, `struct flow_keys_basic`, `struct flow_keys_digest`, and many specific key targets such as `flow_dissector_key_control`, `flow_dissector_key_basic`, address keys, VLAN keys, `flow_dissector_key_ports`, `flow_dissector_key_icmp`, and tunnel option keys. BPF integration uses `struct bpf_flow_dissector` and `struct bpf_flow_keys`.

## Control Flow
Initialization builds dissector key maps and enforces that every dissector has control and basic keys. `__skb_flow_dissect()` chooses packet input from either the skb or explicit raw data, optionally resolves DSA header offsets, resolves the network namespace, and gives an attached BPF flow dissector first chance to parse. If BPF returns a terminal result, `__skb_flow_bpf_to_target()` maps BPF keys into the requested target container.

The native parser loops through link/network protocols with `proto_again`, then through IP next-header state with `ip_proto_again`. It parses IPv4, IPv6, VLAN stacking, PPPoE, TIPC, MPLS, FCoE, ARP/RARP, batman-adv, PTP, HSR/PRP, CFM, GRE, IP-in-IP, IPv6-in-IP, TCP, ICMP, L2TPv3, ESP, AH, and generic transport ports. Return states distinguish good early exit, bad parse, continuing parse, and recursive protocol descent. Final output always records transport offset, network protocol, and IP protocol.

Hash helpers dissect into `struct flow_keys`, canonicalize symmetric address/port ordering where needed, and siphash the selected key range with either the global random key or a caller-provided seed.

## Dependencies
The file depends on core skb helpers, protocol headers, IPv4/IPv6 helpers, VLAN, GRE, PPPoE, MPLS, SCTP/DCCP/TCP/ICMP definitions, PTP classification, DSA support when enabled, BPF namespace attachment, and conntrack labels when `CONFIG_NF_CONNTRACK` is enabled. It uses RCU while reading namespace BPF programs and per-net data, and `net_get_random_once()` for hash key initialization.

## Integration Points
Packet steering and receive/transmit paths use the hash APIs via skb hash fields. Classifier and offload paths consume `struct flow_dissector` targets. BPF can replace or augment native parsing through `NETNS_BPF_FLOW_DISSECTOR`, with root namespace attachment taking precedence over per-net namespace attachment. Tunnel metadata and conntrack extraction connect this parser to route metadata, packet classification, and netfilter state.

## Risks
The parser is performance-sensitive and handles untrusted packet bytes, so offset clamping, recursion limits, and `__skb_header_pointer()` checks are critical. New protocol parsing can accidentally overrun headers, mis-set `thoff`, or create inconsistent hash keys. BPF attachment precedence is intentionally strict; changing root-vs-netns behavior could break isolation assumptions. Hash canonicalization mutates the temporary key structure, so callers must not expect original address order after hashing.

## Test/Build Signals
Build-time signals include `BUILD_BUG_ON()` layout checks, mandatory control/basic key checks in `skb_flow_dissector_init()`, and `core_initcall(init_default_flow_dissectors)`. Runtime warning signals include `DEBUG_NET_WARN_ON_ONCE(!net)` and parser failure returning false. Practical validation should include build coverage with and without BPF, DSA, conntrack, IPv6, and varied tunnel protocols, plus packet tests for fragments, nested encapsulation, VLAN stacking, and skb hash stability.
