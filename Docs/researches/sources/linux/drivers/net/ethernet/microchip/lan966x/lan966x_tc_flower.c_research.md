# Research: sources/linux/drivers/net/ethernet/microchip/lan966x/lan966x_tc_flower.c

## Purpose

`lan966x_tc_flower.c` implements flower classifier offload into the LAN966x VCAP pipeline. It translates supported flow dissector keys into VCAP keys, validates action combinations and chain flow, programs VCAP actions for trap/goto/VLAN pop, deletes rules by cookie, and reports hardware counters.

## Important APIs/Data Structures

- `lan966x_tc_flower()` is the classifier entry point for replace, destroy, and stats commands.
- `lan966x_tc_flower_use_dissectors()` iterates over supported flow dissector keys and fills a `struct vcap_rule`.
- `lan966x_tc_flower_handlers_usage[]` maps dissector IDs to LAN966x-specific or common VCAP TC parser helpers.
- `lan966x_tc_flower_action_check()` validates action presence, hardware stats support, duplicate action types, goto chain requirements, and unsupported trap/pass combinations.
- `lan966x_tc_set_actionset()`, `lan966x_tc_add_rule_link_target()`, and `lan966x_tc_add_rule_link()` configure VCAP action sets and chain-link metadata.
- `lan966x_tc_flower_add()`, `_del()`, and `_stats()` implement command-specific work.

## Control Flow

Add starts by finding the VCAP admin from `f->common.chain_index` in `lan966x_tc_flower()`. `lan966x_tc_flower_add()` validates actions, allocates a VCAP rule for `VCAP_USER_TC`, stores the TC cookie, parses dissector keys, adds chain-target match keys, and processes actions.

Basic key parsing records L3/L4 protocol state and emits VCAP-specific keys. IS1 has special handling for IPv4, IPv6, SNAP, EtherType/length, and TCP/UDP discriminator keys. Control parsing supports `FLOW_DIS_IS_FRAGMENT` and `FLOW_DIS_FIRST_FRAG`, and rejects unsupported control flags. VLAN parsing maps keys differently for IS1 versus later VCAPs. CVLAN is accepted only for IS1.

Action processing supports trap only in IS2, goto through supported chain destinations, and VLAN pop only in ES0. Goto from IS1 to IS2 writes PAG actions; goto from IS1 to ES0 writes ISDX actions. Chain target keys are added for nonzero lookup offsets so downstream rules can match the generated linkage value.

Before installation, the code may adjust ES0 counter action fields, validates the rule with `vcap_val_rule()`, then calls `vcap_add_rule()`. Delete loops over all rules matching the cookie and deletes them. Stats read the VCAP counter by cookie and update TC stats with immediate hardware counters.

## Dependencies

- VCAP core/client/TC helper APIs from `vcap_api.h`, `vcap_api_client.h`, and `vcap_tc.h`.
- LAN966x driver state and constants from `lan966x_main.h`.
- Linux flow dissector and flow action structures provided through TC flower offload.
- Chain and VCAP topology helpers such as `vcap_find_admin()`, `vcap_is_next_lookup()`, `vcap_is_last_chain()`, and `vcap_chain_offset()`.

## Integration Points

- `lan966x_tc.c` dispatches `TC_SETUP_CLSFLOWER` to this file for ingress and egress clsact blocks.
- VCAP generated metadata from `lan966x_vcap_ag_api.c` defines which key/action fields can validate for IS1, IS2, and ES0.
- PTP trap rules use the same VCAP infrastructure but a different user and fixed rule IDs.
- Debugfs VCAP reporting can expose the resulting port keyset configuration and rule state.

## Risks

- Chain validity is central. Non-last chains require a goto as the final action; invalid chain offsets or unsupported destinations must be rejected to avoid unreachable rules.
- Supported actions are narrow: trap, goto, and ES0 VLAN pop. Unexpected TC action combinations return errors.
- Duplicate action IDs are rejected via a bitmask indexed by action ID; action ID values must remain within the mask width assumptions.
- Key handling varies by VCAP type, especially IS1 EtherType and VLAN semantics. A key valid in one VCAP may be unsupported or interpreted differently in another.
- Delete-by-cookie loops can remove multiple rules; cookies must uniquely represent the caller's intended rule set.

## Test/Build Signals

- Build signal: flower dissector keys, VCAP enum fields, and TC helper functions must match this kernel snapshot.
- Positive tests should offload IPv4/IPv6/TCP/UDP/ARP/VLAN/fragment matches into the expected chains with trap, goto, and ES0 VLAN pop actions.
- Negative tests should cover unsupported actions, duplicate actions, trap outside IS2, VLAN pop outside ES0, missing goto on non-last chains, invalid goto destinations, and unsupported CVLAN placement.
- Stats tests should verify packet counters are read from VCAP and surfaced through `tc -s filter`.
