# Research: sources/linux/drivers/net/ethernet/sfc/tc.c

## Purpose
`tc.c` implements SFC/EF100 TC flower offload translation to MAE hardware. It parses flower matches, maps PF/representor/tunnel devices to mports, allocates action sets, manages encap matches, pedit MAC tables, recirculation IDs, conntrack LHS rules, counters, default switching rules, fallback action lists, representor filters, and TC subsystem lifecycle.

## Important APIs/data structures
- Public entry points: `efx_tc_flower()`, `efx_init_struct_tc()`, `efx_init_tc()`, `efx_fini_tc()`, `efx_fini_struct_tc()`, `efx_tc_insert_rep_filters()`, `efx_tc_remove_rep_filters()`, and default-rule helpers.
- Match parsing centers on `efx_tc_flower_parse_match()` and `struct efx_tc_match`.
- Rule replacement paths split into local PF/representor rules, foreign tunnel-device rules, and LHS conntrack rules: `efx_tc_flower_replace()`, `efx_tc_flower_replace_foreign()`, `efx_tc_flower_replace_lhs()`, and foreign LHS variants.
- Resource tables include rhashtables for MAC pedit entries, encap matches, normal rules, LHS rules, and recirc IDs.
- Action translation uses `struct efx_tc_action_set` as a cursor, then writes action sets and action-set lists to MAE firmware.

## Control flow
`efx_tc_flower()` serializes operations under `efx->tc->mutex` and dispatches replace, destroy, and stats commands. Replace first validates offload support and TC state, identifies whether the ingress device is the PF, an owned representor, or a foreign tunnel device, then parses match keys into driver fields. LHS rules are recognized by CT/goto actions and installed into MAE LHS/Outer Rule paths with recirculation IDs and optional CT zones.

Normal local rules reject ingress encap-key matches, assign ingress mport and recirc ID, rewrite some conntrack state masks for MAE limitations, check firmware match capabilities, then parse actions in order. The parser supports drop, redirect, mirror, VLAN pop/push, TTL decrement via pedit/add, full MAC pedits, tunnel encap, tunnel decap that cancels pending encap, and RHS CT NAT. Delivery actions allocate hardware action sets and append them to the rule action-set list; final fall-through delivery goes to PF uplink or representor mport. Encap actions may use fallback action lists until neighbor/encap state is ready.

Destroy first looks for LHS rules, then normal rules, removes hardware rules, releases action sets and auxiliary resources, removes rhashtable entries, and frees memory. Stats finds the counter by cookie and reports deltas through `flow_stats_update()`.

Initialization allocates `efx->tc`, capability storage, counters, encap action state, rhashtables, conntrack state, recirc IDA, default rule/action-list placeholders, and an extra TC channel. Runtime init queries MAE capabilities, installs default PF/wire rules, allocates representor mport and fallback actions, gets MAE tables, registers indirect-device callbacks, and marks TC up. Fini unregisters callbacks, removes defaults/fallbacks/mport, frees MAE tables, and structural fini destroys all tables while warning about leaked rules.

## Dependencies
The file depends on Linux flow dissector/offload, VXLAN/Geneve identification, TC CT actions, `tc_bindings`, `tc_encap_actions`, `tc_conntrack`, MAE firmware helpers, EF100 representor netdev ops, SFC filters, counters, neighbor/encap readiness, and netdev extended ACK reporting.

## Integration points
Representor and PF netdev TC setup call `efx_tc_flower()`. MAE helper functions allocate/free hardware action sets, rules, mports, pedit MAC entries, encap matches, tables, and counters. Indirect tunnel-device registration lets tunnel netdev rules be considered for offload. Default switching rules and representor filters connect MAE mports to PF, wire, and representor RX paths.

## Risks
Action-order translation is constrained by MAE fixed action ordering; unsupported or reordered TC actions must be rejected precisely. Resource unwinding spans firmware objects, rhashtable entries, counters, encap metadata, recirc IDs, and CT zones, so failure paths are high risk. Conntrack handling relies on recirculation and special TCP flag inhibition semantics to keep software state correct. Foreign tunnel rules have overlap constraints around encap matches and pseudo entries. The source snapshot includes several duplicated lines in parser/helper regions, which are build or maintainability risks if literal.

## Test/build signals
Build signals include all MAE, TC counter, encap, conntrack, and representor symbols resolving, plus structure members matching `tc.h`. Runtime signals include extack messages for rejected flower keys/actions, successful hardware rule IDs, default rule installation, representor filter IDs, delayed counter stats deltas, fallback activation for unready encap actions, and teardown warnings for leaked TC rules.
