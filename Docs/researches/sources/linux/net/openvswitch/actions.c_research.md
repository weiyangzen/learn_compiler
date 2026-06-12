# Research: sources/linux/net/openvswitch/actions.c

## Purpose
This file executes Open vSwitch datapath actions against packets. It handles output, userspace upcalls, packet mutation, encapsulation and decapsulation, recirculation, sampling, conntrack, meters, truncation, TTL decrement, PSAMPLE, and recursion/deferred-action management.

## Important APIs and Data Structures
- `ovs_execute_actions()` is the exported entry point from datapath packet processing.
- `do_execute_actions()` is the central action interpreter over nested netlink action attributes.
- `struct ovs_pcpu_storage __percpu *ovs_pcpu_storage` provides recursion level, deferred action FIFO, cloned flow-key storage, fragment data, and RT local lock state.
- Helpers mutate packet state: `push_mpls()`, `pop_mpls()`, `push_vlan()`, `pop_vlan()`, `set_ipv4()`, `set_ipv6()`, `set_tcp()`, `set_udp()`, `push_eth()`, `pop_eth()`, `push_nsh()`, and `pop_nsh()`.
- Control helpers include `clone_execute()`, `process_deferred_actions()`, `execute_recirc()`, `sample()`, `clone()`, `execute_check_pkt_len()`, `execute_dec_ttl()`, and `output_userspace()`.

## Control Flow
`ovs_execute_actions()` increments the per-CPU recursion level, rejects recursion beyond `OVS_RECURSION_LIMIT`, stores the original action length in `OVS_CB(skb)`, and calls `do_execute_actions()`. At top-level return it drains deferred actions.

`do_execute_actions()` walks each action attribute. Output actions clone the skb unless they are the last action. Userspace actions build `dp_upcall_info` and call `ovs_dp_upcall()`. Mutation actions update both skb headers and `struct sw_flow_key`, invalidating or refreshing the key when packet layout changes. Recirculation and nested actions use `clone_execute()`; if key clone storage is exhausted, work is deferred through the per-CPU FIFO. Conntrack actions call `ovs_ct_execute()`, meter drops consume the skb, and explicit drop actions free with OVS drop reasons.

## Dependencies
The file depends on skb manipulation helpers, checksum update APIs, MPLS/VLAN/NSH helpers, IPv4/IPv6 and transport headers, OVS flow keys and action netlink definitions, vport output, datapath upcalls, meters, conntrack, drop reasons, tracepoints, and optional PSAMPLE support.

## Integration Points
`datapath.c` calls `ovs_execute_actions()` for matched flows and userspace packet execute commands. `conntrack.c` supplies CT execution and clearing. `nsh.c` supplies NSH push/pop. `vport` code sends packets from `do_output()`, while `ovs_dp_upcall()` sends action and miss packets to userspace.

## Risks
Action execution consumes skbs in many branches; callers must not assume ownership after successful execution. Key invalidation is critical after actions that change packet layout; stale keys can misdirect later actions. Recursion and deferred FIFO limits intentionally drop packets when exceeded. Packet rewrites must maintain checksums and clear hashes/conntrack state when address or transport fields change. Optional features such as PSAMPLE and conntrack compile into no-op or stub behavior depending on configuration.

## Test and Build Signals
Build signals include successful compilation across feature matrices for NSH, PSAMPLE, conntrack, NAT, MPLS, and meters. Runtime signals include OVS datapath tests for output, userspace upcalls, nested sample/clone/recirc, masked set actions, MPLS/VLAN/ETH/NSH push-pop, CT and CT clear, TTL exception handling, truncation, and recursion-limit drops.
