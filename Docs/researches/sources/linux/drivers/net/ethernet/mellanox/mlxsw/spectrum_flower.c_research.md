# Research: sources/linux/drivers/net/ethernet/mellanox/mlxsw/spectrum_flower.c

## Purpose
This file translates TC flower classifier offloads into mlxsw Spectrum ACL rules. It validates supported match keys and actions, builds ACL key/mask elements, commits rule information, installs/removes rules in ACL rulesets, exposes rule statistics, and creates/destroys flower templates.

## Important APIs/Data Structures
- Public entry points: `mlxsw_sp_flower_replace()`, `mlxsw_sp_flower_destroy()`, `mlxsw_sp_flower_stats()`, `mlxsw_sp_flower_tmplt_create()`, `mlxsw_sp_flower_tmplt_destroy()`, and `mlxsw_sp_flower_prio_get()`.
- `struct mlxsw_sp_acl_rule_info` is the central mutable rule builder. This file fills its key masks, priority, actions, port-range register references, and ingress/egress blocker flags.
- `struct mlxsw_sp_flow_block` provides binding direction, namespace, mixed-bound state, and chain context.
- `struct flow_cls_offload`, `struct flow_rule`, and `struct flow_action` carry the kernel TC flower request.
- ACL key elements include Ethernet addresses, ethertype, IP protocol, IPv4/IPv6 addresses, L4 ports, TCP flags, VLAN ID/PCP, IP TTL/ECN/DSCP, FDB miss, ingress system port, and L4 port-range bits.

## Control Flow
`mlxsw_sp_flower_replace()` first checks priority ordering against matchall filters, gets/creates an ACL ruleset for the chain, creates an ACL rule, parses the flower request into `rulei`, commits `rulei`, and finally adds the rule. Each failure path destroys the partially built rule and releases the ruleset reference.

Parsing starts in `mlxsw_sp_flower_parse()`. It rejects unsupported dissector keys, records the TC priority, parses metadata, control/basic keys, Ethernet/VLAN/IP address keys, port keys, TCP flags, IP fields, and then actions. Action parsing prepends count actions when immediate hardware stats are requested, validates action ordering and multiplicity, and appends ACL actions such as terminate, drop, trap, jump, redirect, mirror, VLAN mangle, priority, mangle, police, and sample.

Destroy and stats look up the same ruleset and rule by cookie. Template create parses a synthetic rule only for element usage, then gets a ruleset using the parsed key usage; template destroy drops both the lookup reference and the extra reference retained by create.

## Dependencies
The file depends on Linux TC flow dissector/action APIs and mlxsw ACL helper APIs. It calls into ACL ruleset/rule management, ACL action appenders, dummy FID lookup, port-range register allocation, matchall priority lookup, policer action setup, mirror/sample helpers, and mlxsw port validation. Register programming is indirect through the ACL subsystem rather than done directly here.

## Integration Points
- TC flower offload operations enter through the exported replace/destroy/stats/template functions.
- Matchall integration is bidirectional: flower checks existing matchall priorities and matchall checks flower priorities.
- `FLOW_ACTION_POLICE` integrates with the policer manager through `mlxsw_sp_acl_rulei_act_police()`.
- L4 port range matches allocate port range registers via `mlxsw_sp_port_range_reg_get()`, storing register indices in `rulei` for later release by ACL rule cleanup.
- Redirect and mirror actions integrate with device/FID/SPAN forwarding logic through ACL action helpers.

## Risks
- Rule direction matters. Drop, redirect, and VLAN matches set ingress/egress blocker flags; missing these would allow later block bindings that hardware cannot support.
- Port range registers are scarce and refcounted outside this file, so parse failures after allocation must rely on rule cleanup to release them.
- Action ordering constraints are strict: multiple mirror/police/sample actions, mirror after sample, sample after mirror, and invalid police conform/exceed behavior are rejected.
- IPv6 plus mangle is rejected after action parsing through `rulei->ipv6_valid`, so changes to mangle support must revisit that late validation.
- Priority ordering against matchall is part of behavior, not just optimization; reversing it can change packet processing semantics.

## Test/Build Signals
- Compile coverage should catch mismatches with flow action/dissector API changes and ACL helper signatures.
- Runtime TC tests should cover supported and rejected match keys, ingress and egress blocks, mixed-bound blocks, chain jumps, redirect, mirror, sample, police, port ranges, and template create/destroy.
- Stats tests should verify packet/byte/drop/lastuse updates and behavior after rule deletion.
