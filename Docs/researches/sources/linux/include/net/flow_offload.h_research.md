# Research: sources/linux/include/net/flow_offload.h

## Purpose
Defines the kernel contract for tc flow rule matching, actions, hardware stats, and flow block callback registration used by offload-capable drivers and classifiers.

## Important APIs/Data Structures
`struct flow_match` holds a dissector plus key/mask blobs, while `flow_match_*` wrappers expose typed key and mask pairs. `struct flow_action_entry` models a single tc action with a large union for redirect, VLAN, tunnel, mangle, checksum, mark, queue, sample, police, conntrack, MPLS, gate, PPPoE, and control actions. `struct flow_action`, `struct flow_rule`, `struct flow_stats`, `struct flow_block_offload`, and `struct flow_block_cb` describe complete rules, statistics, and callback binding.

## Control Flow
Classifiers allocate or receive a `flow_rule`, inspect `flow_rule_match_key()`, extract typed matches with `flow_rule_match_*()`, and iterate actions with `flow_action_for_each`. Drivers validate hardware stats choices with `flow_action_hw_stats_check()` or `flow_action_basic_hw_stats_check()`. Flow blocks bind or unbind callback objects through the callback allocation, add/remove, refcount, and setup helpers.

## Dependencies
Depends on list and netlink infrastructure and on `net/flow_dissector.h`. Many fields reference networking types declared elsewhere, including `net_device`, `Qdisc`, `ip_tunnel_info`, `psample_group`, `nf_flowtable`, and netlink extended ACKs.

## Integration Points
Bridges tc classifiers/actions to NIC and switchdev drivers. It also integrates with indirect block offload for representors or lower devices, conntrack offload, tunnel encap/decap, and hardware statistics reporting.

## Risks
Action union interpretation depends strictly on `id`; mismatches can produce invalid offload programming. Mixed hardware stats modes are rejected, so drivers must report support consistently. Callback list manipulation and refcounts are sensitive during bind/unbind and indirect device teardown.

## Test/Build Signals
Build coverage comes from tc offload users and drivers. Good runtime signals include tc flower offload add/delete/stats, unsupported flag extack messages, multi-action hardware stats validation, indirect block binding, and driver teardown with outstanding callbacks.
