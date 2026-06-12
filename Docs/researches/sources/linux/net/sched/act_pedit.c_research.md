# Research: sources/linux/net/sched/act_pedit.c

## Purpose
`act_pedit.c` implements the generic tc packet editor. It applies one or more 32-bit masked edits to packet headers, optionally relative to extended header types such as Ethernet, network, IPv4, IPv6, TCP, or UDP.

## Important APIs/Data Structures
The action is registered as `act_pedit_ops`, kind `pedit`, ID `TCA_ID_PEDIT`. Configuration lives in RCU-managed `struct tcf_pedit_parms`, which stores flags, key count, max offset hint, an array of `struct tc_pedit_key`, optional extended key descriptors `struct tcf_pedit_key_ex`, and the control action.

Important functions include `tcf_pedit_keys_ex_parse()`, `tcf_pedit_init()`, `pedit_skb_hdr_offset()`, `pedit_l4_skb_offset()`, `tcf_pedit_act()`, `tcf_pedit_dump()`, and `tcf_pedit_offload_act_setup()`.

## Control Flow
Initialization accepts either legacy `TCA_PEDIT_PARMS` or extended `TCA_PEDIT_PARMS_EX`, validates key count and attribute length, parses optional `TCA_PEDIT_KEYS_EX`, validates the tc control action, duplicates key arrays, sanitizes dynamic-offset shifts, computes `tcfp_off_max_hint`, and RCU-swaps the parameter block.

Runtime processing first ensures enough writable bytes for the maximum hinted offset, updates stats, then walks each key. For each edit it determines the base header offset, optionally reads an `at` byte and applies `offmask`/`shift`, validates final offset bounds, obtains or copies the 32-bit word, computes the new value for `SET` or `ADD`, writes the masked result, and stores copied data back with `skb_store_bits()` when needed. Bad edits increment overlimit qstats but still return the configured action.

## Dependencies
The file depends on skb header access helpers, IPv4 and IPv6 parsing, `ipv6_find_hdr()` for L4 offsets, tc action and classifier APIs, netlink nested attribute parsing, RCU cleanup, and flow action offload structures.

## Integration Points
Netlink uses legacy and extended pedit attributes. Offload maps each key to `FLOW_ACTION_MANGLE` for set or `FLOW_ACTION_ADD` for add during bind, including htype, mask, value, and offset. For non-bind offload validation, all keys must share the same command.

## Risks
Offset handling is the highest-risk area: negative offsets may refer to headroom, dynamic `at` offsets need bounds checks, and edits must be 32-bit aligned. Extended header offsets can fail if transport headers cannot be located, especially with IPv6 extension headers. `skb_ensure_writable()` uses a hint, but each dynamic offset still needs validation. Bad edits do not necessarily drop the packet, so callers must understand qstats versus action result semantics.

## Test/Build Signals
Build signals include compilation with IPv6 helper availability and pedit module registration. Runtime tests should cover legacy and extended keys, multiple keys, set/add commands, invalid alignment, out-of-bounds positive and negative offsets, IPv4 and IPv6 TCP/UDP header-relative edits, malformed packets, dump round-trips, RCU replacement cleanup, and offload entry generation.
