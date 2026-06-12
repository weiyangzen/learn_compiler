# Research: sources/linux/drivers/net/ethernet/marvell/prestera/prestera_flower.c

## Purpose

This file translates TC flower classifier offloads into Prestera ACL rules and templates. It parses supported flower match keys, validates and encodes supported actions, manages ACL ruleset references, supports chain templates, enforces priority ordering relative to matchall filters, and reports delayed hardware stats.

## Important APIs and Data Structures

- `prestera_flower_replace()` creates or updates an ACL rule for a flower filter.
- `prestera_flower_destroy()` deletes a rule by cookie and chain.
- `prestera_flower_stats()` reads ACL rule counters and updates TC stats.
- `prestera_flower_tmplt_create()` and `prestera_flower_tmplt_destroy()` manage chain templates.
- `prestera_flower_template_cleanup()` releases all template-held ruleset references during block destruction.
- `prestera_flower_prio_get()` exposes ACL ruleset priority bounds to matchall code.
- `struct prestera_flower_template` stores a referenced ruleset and chain index for template cleanup.

## Control Flow

For replace, `prestera_flower_replace()` first calls `prestera_flower_prio_check()` to make sure flower priority ordering does not conflict with installed matchall rules. It obtains a ruleset for `f->common.chain_index`, creates an ACL rule keyed by TC cookie and chain, parses the flower classifier into `rule->re_key.match` and `rule->re_arg`, offloads the ruleset if needed, then adds the rule to hardware. Errors destroy the partially created rule and release the ruleset reference.

`prestera_flower_parse()` accepts only meta, control, basic, Ethernet address, IPv4/IPv6 address, ICMP, L4 port, port range, and VLAN keys. It sets ACL match fields with helper macros. Metadata ingress-ifindex matching resolves the netdev in `block->net`, requires it to be a Prestera port, and encodes SYS_PORT/SYS_DEV. L4 port matching is allowed only when the parsed IP protocol is TCP or UDP.

`prestera_flower_parse_actions()` validates hardware stats type and supports accept, drop, trap, police, and goto. Delayed stats enable ACL counters and map chain/direction to a counter client. Goto actions are forward-only and create a reference to the target chain ruleset for jump action encoding.

Templates parse a rule-shaped mask, set PCL ID in the keymask, store the ruleset keymask, try to offload the ruleset, then keep a ruleset reference in the block template list.

Stats lookup the ruleset and rule by chain/cookie, read ACL counters, and update TC with `FLOW_ACTION_HW_STATS_DELAYED`.

## Dependencies

The file depends on kernel packet classifier and flow dissector APIs, Prestera core types, `prestera_acl` rule/ruleset APIs, flow block state from `prestera_flow.h`, matchall priority access, and ACL counter client mapping. It assumes ACL match field names and action structures match the fields written by `rule_match_set()` and `rule_match_set_n()`.

## Integration Points

- Called from `prestera_flow.c` for `TC_SETUP_CLSFLOWER` commands.
- Coordinates priority ordering with `prestera_matchall.c`.
- Uses ACL subsystem functions for ruleset creation, offload, lookup, keymask storage, rule add/delete, and stats.
- Uses kernel net namespace lookup for ingress-ifindex meta matching.
- Chain goto actions integrate with ACL chain indexes and ruleset indexes.

## Risks

- IPv6 address keys are listed as supported in the dissector mask, but the parser only handles IPv4 address extraction via `addr_type == FLOW_DISSECTOR_KEY_IPV4_ADDRS`; IPv6 matching may be accepted without being encoded unless covered elsewhere.
- `FLOW_DISSECTOR_KEY_PORTS_RANGE` does not explicitly validate TCP/UDP protocol like exact ports do.
- The action parser uses the first action entry to decide hardware stats behavior for the entire action list.
- Goto actions hold a ruleset reference in `rule->jump_ruleset`; cleanup relies on ACL rule destruction to release it.
- Template create comments acknowledge that ruleset offload failure is ignored because the template operation cannot be rejected cleanly after certain stages.
- Metadata ingress-ifindex requires a full `0xFFFFFFFF` mask and an existing Prestera netdev.

## Test and Build Signals

- Build signal is successful compilation against TC flower, flow dissector, and ACL helper APIs.
- Functional tests should add flower rules for Ethernet, VLAN, IPv4, TCP/UDP ports, ICMP, metadata ingress-ifindex, port ranges, and supported actions.
- Negative tests should cover unsupported keys, unsupported actions, non-forward goto, duplicate actions, invalid ingress-ifindex mask, non-Prestera ingress devices, and non-TCP/UDP L4 exact ports.
- Stats tests should verify `tc -s filter show` reports delayed hardware counters after packets hit offloaded rules.
- Template tests should create/destroy chain templates and then remove the block without template-list WARNs.
