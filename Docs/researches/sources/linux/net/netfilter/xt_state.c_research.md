# Research: sources/linux/net/netfilter/xt_state.c

## Purpose
`xt_state.c` implements the legacy `state` match, matching packets by simplified conntrack state bits.

## Important APIs/data structures
The match consumes `struct xt_state_info`, mainly a statemask. `state_mt()` derives state from `nf_ct_get()` and `IP_CT_*` values. Check and destroy callbacks pin and unpin conntrack.

## Control flow
Rule insertion calls `nf_ct_netns_get()`. Packet matching maps conntrack state, missing state, invalid state, and untracked packets to legacy state bits and compares them with the configured mask. Rule deletion releases conntrack support.

## Dependencies
Dependencies include x_tables and `nf_conntrack`.

## Integration points
Aliases `ipt_state` and `ip6t_state` expose the match. It is a simpler legacy interface overlapping with `xt_conntrack`.

## Risks
The reduced state model cannot express NAT status, tuples, or expiry. Behavior for packets without conntrack state must remain compatible with legacy userspace expectations.

## Test/build signals
Build requires conntrack and xtables. Tests should cover each state bit, untracked and invalid packets, IPv4/IPv6 insertion, get/put balance, and userspace `-m state` compatibility.
