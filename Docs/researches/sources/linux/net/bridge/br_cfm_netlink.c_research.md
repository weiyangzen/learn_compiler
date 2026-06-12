# Research: sources/linux/net/bridge/br_cfm_netlink.c

## Purpose
`br_cfm_netlink.c` is the netlink front end for bridge Connectivity Fault Management. It validates nested bridge CFM attributes, translates them into typed CFM configuration structures, calls the core CFM operations, and serializes CFM configuration and status back into bridge link netlink messages.

## Important APIs and Data Structures
The file defines `nla_policy` arrays for every CFM nested attribute group: MEP create/delete/config, CC config, peer MEP add/remove, RDI, CCM TX, and the top-level CFM container.

Parser helpers include `br_mep_create_parse()`, `br_mep_delete_parse()`, `br_mep_config_parse()`, `br_cc_config_parse()`, `br_cc_peer_mep_add_parse()`, `br_cc_peer_mep_remove_parse()`, `br_cc_rdi_parse()`, and `br_cc_ccm_tx_parse()`.

External bridge netlink hooks are `br_cfm_parse()`, `br_cfm_config_fill_info()`, and `br_cfm_status_fill_info()`. These functions bridge between `IFLA_BRIDGE_CFM_*` uAPI attributes and `br_cfm.c` state.

## Control Flow
`br_cfm_parse()` receives a bridge or port context, fixes the bridge pointer when called for a port, parses the top-level nested CFM attributes with `br_cfm_policy`, and then processes each present nested operation in a fixed order. It stops and returns immediately on the first parse or core operation error.

Each parse helper validates required attributes, uses the appropriate nested policy for type/range checking, initializes a local CFM structure, copies scalar or binary fields from netlink attributes, and calls the matching core function such as `br_cfm_mep_create()` or `br_cfm_cc_ccm_tx()`.

`br_cfm_config_fill_info()` iterates all MEPs and peer MEPs under RCU and emits nested netlink records for create info, MEP config, CC config, RDI, CCM TX config, and peer MEP membership. `br_cfm_status_fill_info()` emits MEP status and peer CC status; when called for `getlink`, it clears one-shot "seen" status bits after reporting them.

## Dependencies
The file depends on generic netlink/nla helpers, bridge private and CFM private headers, uAPI attribute IDs from `if_bridge.h`, CFM length constants, RCU iteration, sk_buff netlink append helpers, and core CFM functions implemented in `br_cfm.c`.

## Integration Points
Bridge netlink setlink/dellink/getlink paths call `br_cfm_parse()`, `br_cfm_config_fill_info()`, and `br_cfm_status_fill_info()` when `CONFIG_BRIDGE_CFM` is enabled. User-space bridge tools provide and consume the `IFLA_BRIDGE_CFM` nested attributes handled here.

The parse functions do not implement CFM behavior directly; they integrate with `br_cfm.c` for validation that depends on bridge state, such as port membership, duplicate instances, and runtime timer changes.

## Risks
Attribute presence and range validation are the main safety boundary between user space and CFM core state. Missing required checks can create partially initialized CFM structures; overly narrow policies can reject valid future values. The ordered processing in `br_cfm_parse()` is not transactional, so a netlink message containing multiple CFM operations can partially apply before a later operation fails.

Dump paths can fail with `-EMSGSIZE` after partially appending nested attributes. Status fill also clears one-shot flags on getlink, so callers and tests must account for read-to-clear semantics.

## Test and Build Signals
Build requires `CONFIG_BRIDGE_CFM`. Netlink tests should cover every required-attribute error, policy range rejection for MD level and MEP IDs, multi-operation parse ordering, create/config/peer/RDI/TX success cases, config dumps, status dumps, `-EMSGSIZE` handling with small skbs, and read-to-clear status behavior.
