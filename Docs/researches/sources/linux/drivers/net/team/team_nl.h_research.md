# Research: sources/linux/drivers/net/team/team_nl.h

## Purpose
`team_nl.h` declares the generated generic-netlink policies and operation table used by the team driver. It is the small generated header that connects `team_nl.c` static data with the handler implementations in `team_core.c`.

## Important APIs/data structures
The header declares `team_attr_option_nl_policy[]`, `team_item_option_nl_policy[]`, `team_nl_policy[]`, and `team_nl_ops[4]`. It also declares the doit handlers `team_nl_noop_doit()`, `team_nl_options_set_doit()`, `team_nl_options_get_doit()`, and `team_nl_port_list_get_doit()`.

It includes netlink, generic netlink, and `<uapi/linux/if_team.h>` so array sizes and command identifiers match the public team ABI.

## Control flow
The header has no runtime control flow. Compile-time inclusion lets `team_nl.c` define the generated tables and lets `team_core.c` reference them when constructing `team_nl_family`.

## Dependencies
The file depends on generated UAPI constants from `if_team.h` and generic netlink types such as `struct nla_policy`, `struct genl_small_ops`, `struct sk_buff`, and `struct genl_info`.

## Integration points
`team_nl.c` provides the declared policies and ops table. `team_core.c` provides the declared handler functions and consumes the generated tables during generic netlink family registration.

## Risks
The header is generated from `Documentation/netlink/specs/team.yaml`; manual changes risk divergence from both `team_nl.c` and the YAML source. Handler declarations must remain signature-compatible with generic netlink expectations, and the hard-coded `team_nl_ops[4]` declaration must match the definition.

## Test/build signals
Build signals are successful compilation of both generated netlink data and team core handlers. ABI validation should confirm the generated header, generated C file, UAPI constants, and YAML-derived userspace expectations remain synchronized.
