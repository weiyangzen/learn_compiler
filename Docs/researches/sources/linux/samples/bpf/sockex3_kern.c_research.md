# Research: sources/linux/samples/bpf/sockex3_kern.c

## Purpose
Demonstrates socket-filter tail calls by building a multi-stage parser for Ethernet, VLAN, MPLS, IPv4, IPv6, and selected transport protocols.

## Important APIs/Data Structures
Defines parser stage constants, `struct flow_key_record`, `struct globals`, array map `percpu_map`, hash map `hash_map`, program-array map `prog_array_init`, parser programs `bpf_func_ip`, `bpf_func_ipv6`, `bpf_func_vlan`, `bpf_func_mpls`, helper `parse_eth_proto`, and `main_prog`.

## Control Flow
`main_prog` initializes network offset in `skb->cb[0]` and dispatches by EtherType through tail calls. Stage programs update offsets and flow fields, recursively dispatch encapsulated protocols, and `update_stats` records packets/bytes for TCP, UDP, and ICMP flows.

## Dependencies
Depends on BPF tail calls, program arrays, legacy packet loads, per-CPU scratch storage via map, and socket filter context.

## Integration Points
Loaded by `sockex3_user.c`, which locates `main_prog`, attaches it, and prints flow map entries.

## Risks
The scratch map uses `bpf_get_smp_processor_id` as key with `max_entries=32`, so systems with higher CPU IDs may miss globals. Tail-call depth and map initialization are critical. IPv6 addresses are hash-compressed.

## Test/Build Signals
Verifier and loader must accept initialized `prog_array_init`; runtime map entries should appear for ping or netperf traffic.
