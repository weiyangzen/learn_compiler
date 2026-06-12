# Research: sources/linux/drivers/net/ethernet/microchip/sparx5/sparx5_tc_flower.c

## Purpose
Implements TC flower offload to Sparx5 VCAP rules. It parses flower dissectors, validates action combinations, selects VCAP keysets, programs VCAP actions, manages rule templates, supports chained lookups, collects counters, and allocates PSFP resources for gate/police actions.

## Important APIs/Data Structures
The public entry point is `sparx5_tc_flower()`. Important local structures are `struct sparx5_wildcard_rule`, `struct sparx5_multiple_rules`, and `struct sparx5_tc_flower_template`. The code uses VCAP objects such as `struct vcap_control`, `struct vcap_admin`, `struct vcap_rule`, `struct vcap_counter`, and PSFP structs `sparx5_psfp_sg`, `sparx5_psfp_fm`, and `sparx5_psfp_sf`.

## Control Flow
Replace first validates actions and goto placement, allocates a VCAP rule for the chain, parses supported dissectors into VCAP keys, adds counters and chain-target keys, then iterates actions. Actions map to trap, mirror, redirect, accept, goto, VLAN pop/push/modify, gate, and police handling. Gate/police actions allocate PSFP gate/filter/meter resources and install ISDX actions. Finally, a template keyset is used if present; otherwise the code chooses compatible port keysets and may add extra wildcarded rules for `ETH_P_ALL`. Destroy removes every VCAP rule with the cookie and frees PSFP resources attached to the first rule. Stats read VCAP counters. Template create/destroy changes per-port VCAP keyset selection.

## Dependencies
Depends on TC flow dissectors, VCAP API/client helpers, VCAP TC parsing helpers, Sparx5 VCAP implementation hooks, PSFP APIs, and enum action encodings from `sparx5_tc.h`.

## Integration Points
Dispatched by `sparx5_tc.c` for clsflower blocks. PSFP allocation goes through `sparx5_psfp.c`. Chaining interacts with matchall goto lookup enabling and VCAP chain metadata.

## Risks
Partial failures after PSFP allocations can leave resources unless the failure path reaches destroy later. Action-combination validation is strict; new combinations require hardware-specific reasoning. Multi-keyset expansion relies on rule ordering so destroy frees resources once.

## Test/Build Signals
Runtime tests should cover supported dissectors, invalid fragment masks, goto chains, counters, templates, trap/mirror/redirect, VLAN actions, gate/police PSFP offload, destroy cleanup, and stats. Build signals include VCAP and TC API compatibility.
