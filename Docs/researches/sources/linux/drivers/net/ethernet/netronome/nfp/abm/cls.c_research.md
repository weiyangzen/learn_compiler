# Research: sources/linux/drivers/net/ethernet/netronome/nfp/abm/cls.c

## Purpose
`abm/cls.c` implements TC u32 classifier offload for the NFP Advanced Buffer Management app. It accepts a narrow DSCP-priority matching subset, converts installed filters into firmware priority-to-band maps, detects conflicts, and registers a TC block callback for ABM representors.

## Important APIs/Data Structures
`struct nfp_abm_u32_match` stores an offloaded u32 filter handle, target band, DSCP mask/value, and list node. `nfp_abm_u32_check_knode()` validates that a TC u32 knode is terminal, action-free, chain-0 compatible, has one fixed key, matches only DSCP class-selector bits for IPv4 or IPv6, and maps to a valid ABM band. `nfp_abm_update_band_map()` packs DSCP priority decisions into `alink->prio_map` and calls `nfp_abm_ctrl_prio_map_update()`.

## Control Flow
The TC block callback accepts only `TC_SETUP_CLSU32` and IP/IPv6 protocols. New or replacement knodes are validated, converted into DSCP mask/value fields, checked against existing matches for conflicting overlapping rules, added or updated in `alink->dscp_map`, and then the packed map is written to firmware. Delete commands remove the matching handle and refresh the map. Unsupported TC setup types and commands return `-EOPNOTSUPP` with extack messages where possible.

## Dependencies
The file depends on TC classifier offload types (`tc_cls_u32_offload`, `tc_cls_u32_knode`), flow block callback setup, Netronome representors, ABM app state from `main.h`, firmware control routines in `ctrl.c`, and qdisc status update helpers. It uses bit operations, list management, and netlink extack diagnostics.

## Integration Points
`nfp_abm_setup_cls_block()` is the exported ABM classifier setup entry used by `abm/main.c` from `nfp_abm_setup_tc()` for `TC_SETUP_BLOCK`. It integrates TC u32 offloads with the per-link DSCP map and firmware mailbox/rtsym update path. It also calls `nfp_abm_qdisc_offload_update()` because qdisc offload state can depend on whether priority mapping is active.

## Risks
The supported TC u32 subset is intentionally narrow; filters with actions, linking, hashing, variable offsets, marks, multiple keys, unsupported protocols, or masks outside firmware DSCP capability are rejected. Conflict detection is based on overlapping masks and bands; mistakes would send ambiguous DSCP-to-band maps. Error handling deletes the attempted knode on validation or update failure, which can remove an existing rule for the same handle.

## Test/Build Signals
Build signals require `CONFIG_NFP_APP_ABM_NIC` and TC classifier offload definitions. Runtime signals include successful attachment of a u32 filter matching IPv4/IPv6 DSCP bits, firmware priority map update success, extack messages for unsupported filters, conflict rejection for overlapping rules with different bands, and map cleanup after filter deletion.
