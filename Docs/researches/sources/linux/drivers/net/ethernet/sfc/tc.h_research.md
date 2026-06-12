# Research: sources/linux/drivers/net/ethernet/sfc/tc.h

## Purpose
`tc.h` defines the EF100/SFC traffic-control offload data model and public APIs for flower match-action, encap, conntrack, representor default rules, counters, and TC state lifecycle.

## Important APIs/data structures
- `struct efx_tc_match_fields` captures MAE match fields: ingress port, recirculation ID, L2/L3/L4 fields, tunnel outer fields, and conntrack state/mark/zone.
- `struct efx_tc_action_set` and `struct efx_tc_action_set_list` model hardware action sets and ordered lists.
- `struct efx_tc_flow_rule` and `struct efx_tc_lhs_rule` represent normal action rules and conntrack left-hand-side rules.
- `struct efx_tc_encap_match`, `struct efx_tc_recirc_id`, and `struct efx_tc_mac_pedit_action` are refcounted auxiliary table entries.
- `struct efx_tc_state` owns MAE capabilities, rhashtables, recirc ID allocator, conntrack metadata, representor mport/filter IDs, counter flush state, default rules, fallback action lists, and setup state.
- Public functions include `efx_tc_flower()`, default-rule helpers, representor filter helpers, and TC init/fini functions.

## Control flow
The header has minimal inline flow. `efx_tc_match_is_encap()` reports whether a mask includes tunnel outer fields; `efx_ipv6_addr_all_ones()` supports exact IPv6 mask validation. The rest defines structures consumed by `tc.c` and related TC modules.

## Dependencies
It depends on Linux flow offload definitions, rhashtable, core SFC `net_driver.h`, and TC counter definitions. It forward-declares encap and representor types that are completed in adjacent modules.

## Integration points
`tc.c` implements the declared APIs. Other TC-related files, representor code, MAE code, encap action code, conntrack code, and counter code share these structures. `efx->tc` points to `struct efx_tc_state`.

## Risks
Structure fields mirror firmware MAE capabilities and software offload semantics; layout or semantic changes need coordinated updates across TC, MAE, counters, encap, and conntrack. Refcounted auxiliary entries must be released exactly once by rule teardown. The config-dependent IPv6 fields require matching handling in parser code.

## Test/build signals
Build signals include all users agreeing on structure definitions and function prototypes. Runtime signals are TC flower offload acceptance/rejection, default switching rule setup, representor RX filter setup, counter updates, and clean teardown with empty rhashtables/IDA.
