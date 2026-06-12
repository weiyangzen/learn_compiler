# Research: sources/linux/net/sched/em_ipt.c

## Purpose
`em_ipt.c` implements `TCF_EM_IPT`, an extended match wrapper around selected x_tables matches. In this source it supports the `"policy"` and `"addrtype"` xt matches, allowing TC ematch expressions to reuse iptables-style match logic.

## Important APIs and Data Structures
- `em_ipt_ops` registers the ematch kind.
- `struct em_ipt_match` stores the loaded `xt_match`, hook, nfproto, and aligned match-private data.
- `em_ipt_policy` parses match name, revision, hook, nfproto, and match data.
- `em_ipt_xt_matches` whitelists supported xt match names and per-match validation callbacks.

## Control Flow
`em_ipt_change()` parses attributes, requires hook/name/data/nfproto, accepts IPv4 or IPv6, validates match-specific constraints, loads the xt match with `xt_request_find_match()`, copies aligned match data, and runs `xt_check_match()` with a synthetic filter-table context. On failure it frees data and drops the module reference.

`em_ipt_match()` accepts IPv4/IPv6 packets only, pulls the network header, resolves the incoming device under RCU, initializes `nf_hook_state`, fills `xt_action_param`, and invokes the xt match callback. Destroy calls the xt match destructor when present, drops the module reference, and frees storage. Dump emits the match metadata and usersize/matchsize data.

## Dependencies
The module depends on x_tables, IPv4/IPv6 netfilter headers, netlink parsing, RCU device lookup, and TC ematch registration.

## Integration Points
It integrates TC ematch trees with a constrained subset of xtables match modules. User space supplies `TCA_EM_IPT_*` attributes rather than raw classifier options. `em->net` ties validation and matching to the owning network namespace.

## Risks
Only whitelisted match names are accepted. Policy match is restricted to revision 0 and `NF_INET_PRE_ROUTING`; addrtype is restricted to revision 1. The xt module reference and optional destroy callback must be balanced. Match data length is aligned for x_tables, so dump uses xt usersize or matchsize rather than the original netlink length.

## Test/Build Signals
Build requires x_tables and registration of `TCF_EM_IPT`. Runtime tests should cover unsupported match names, unsupported revisions, invalid nfproto, policy hook rejection, successful IPv4/IPv6 addrtype or policy matches, module ref release on errors and destroy, and netlink dump round trip.
