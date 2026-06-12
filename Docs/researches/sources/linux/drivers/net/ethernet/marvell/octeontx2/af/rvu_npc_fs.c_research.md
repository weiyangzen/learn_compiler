# Research: sources/linux/drivers/net/ethernet/marvell/octeontx2/af/rvu_npc_fs.c

## Purpose

`rvu_npc_fs.c` implements NPC flow steering. It scans the active key extraction profile to determine which packet fields are available in the MCAM key, converts mailbox flow requests into MCAM key/action data, maintains the software list of installed flow rules, and handles install/delete/query operations for flow-based steering.

The file bridges high-level flow features such as DMAC, VLAN, IPv4/IPv6, L4 ports, ICMP fields, TCP flags, IPsec SPI, MPLS, and multicast/broadcast state into low-level MCAM keyword masks and action registers.

## Important APIs and Data Structures

- Feature discovery: `npc_flow_steering_init()`, `npc_is_feature_supported()`, `npc_get_field_name()`, `npc_scan_kex()`, and `npc_scan_verify_kex()` populate `mcam->rx_key_fields`, `mcam->tx_key_fields`, `mcam->rx_features`, and `mcam->tx_features`.
- Field placement: `npc_set_kw_masks()`, `npc_set_layer_mdata()`, `npc_scan_parse_result()`, `npc_scan_exact_result()`, and `npc_scan_ldata()` map parse-result nibbles and layer-data extractors to keyword masks.
- Flow encoding: `npc_update_entry()`, `npc_update_flow()`, `npc_update_ipv6_flow()`, `npc_update_vlan_features()`, and `npc_update_field_hash()` produce `struct mcam_entry_mdata` keyword values/masks.
- Rule lifecycle: `rvu_mbox_handler_npc_install_flow()`, `npc_install_flow()`, `rvu_mbox_handler_npc_delete_flow()`, `npc_mcam_enable_flows()`, and `npc_mcam_disable_flows()` maintain `struct rvu_npc_mcam_rule` records and hardware entries.
- Entry abstraction: `npc_populate_mcam_mdata()` abstracts legacy `struct mcam_entry` and CN20K `struct cn20k_mcam_entry`.
- Exact-match integration: `npc_install_mcam_drop_rule()` creates a reserved MCAM rule that drops packets when exact-match lookup reports a miss/hit condition according to the programmed exact-result bits.

## Control Flow

Initialization begins when `npc_flow_steering_init()` initializes `mcam->mcam_rules` and calls `npc_scan_verify_kex()`. The scan reads parse-nibble enable bits from `NPC_AF_INTFX_KEX_CFG`, records parse-result fields such as channel and layer types, scans LDATA extractors for recognizable header fields, checks that mandatory channel extraction exists and is not overwritten, and builds per-interface supported feature masks.

Multi-layer fields need special handling. `npc_handle_multi_layer_fields()` collapses ethertype and outer VLAN TCI from untagged, tagged, and double-tagged layouts only when the extracted positions agree. If positions differ or higher layers overwrite fields, the feature is withheld.

Flow installation starts in `rvu_mbox_handler_npc_install_flow()`. It validates the NPC interface, optionally allocates a CN20K MCAM entry sized by required keyword count, handles the case where DMAC is unavailable but LXMB can express broadcast/multicast, resolves the target PF/VF/representor, checks unsupported fields, fills missing DMAC from the target MAC, verifies NIXLF state, and serializes installation with `rswitch->switch_lock`.

`npc_install_flow()` then builds the MCAM entry. It writes requested packet fields with `npc_update_flow()`, adds channel or PF_FUNC selectors through RX/TX-specific update helpers, resolves multicast action indices, appends default unicast rule attributes when requested, updates or creates the software rule object, handles counters on legacy hardware, and finally delegates to the proper legacy or CN20K MCAM write handler.

Flow deletion collects matching rules into a temporary list under `mcam->lock`, then disables and frees each non-default rule. Enable/disable paths later walk the rule list and target maps to re-enable rules after NIXLF initialization or disable rules when a target goes away.

## Dependencies

This file depends on `rvu_npc.c` for MCAM read/write/enable/index/counter helpers and on `rvu_npc_hash.c` for hash-based IPv6 field update. It uses `rvu_reg.h`, `npc.h`, `rvu.h`, `rvu_npc_fs.h`, `rvu_npc_hash.h`, and CN20K register/NPC headers.

It depends on NIX multicast and ratelimit helpers, representor and switchdev state, PF/VF ownership helpers, and mailbox request/response structs. Hardware access uses `rvu_read64()` and `rvu_write64()` through register macros for KEX, MCAM, counters, and CN20K extended entries.

## Integration Points

- `rvu_npc_init()` calls `npc_flow_steering_init()` after MCAM resources and MKEX profiles are configured.
- Default rule installers in `rvu_npc.c` call `rvu_mbox_handler_npc_install_flow()` with synthesized requests.
- User or PF/VF mailbox requests enter through install/delete/get-field-status handlers.
- NIX attach/init code calls `npc_mcam_enable_flows()` to activate deferred RX rules and `npc_mcam_disable_flows()` to quiesce VF-targeted rules.
- Exact-match initialization uses `npc_install_mcam_drop_rule()` to reserve and program drop rules tied to exact table results.

## Risks

- Feature support is inferred from the active MKEX profile. A profile that moves fields, overlaps fields, or extracts only partial IPv6 data can silently change which flows are accepted.
- `npc_update_entry()` must correctly align values across up to three 64-bit keywords. Off-by-one shifts or wrong masks would program broad or incorrect matches.
- Some flow request fields are mutated in-place, including `req->features`, `req->entry`, `req->chan_mask`, and default DMAC. Callers must not assume the request remains unchanged.
- Rule-list locking is split from hardware writes in a few paths to avoid deadlock. Changes must preserve list consistency when writes fail.
- Default rules are AF-owned but can represent PF/VF behavior; permission and owner relaxation are delicate.
- CN20K allocation and write paths use a different MCAM entry shape and keyword count calculation. Cross-silicon changes require separate validation.

## Test and Build Signals

- Build should catch missing declarations in `rvu_npc_fs.h`, CN20K type mismatches, and endian conversion issues in IPv4/IPv6/L4 field handling.
- Initialization tests should verify that a valid MKEX profile exposes mandatory channel fields and expected DMAC/VLAN/IP/L4 features.
- Flow tests should cover RX and TX install paths, PF installing for VF, representor installs, default-rule append, counter add/remove, multicast action resolution, delete by entry/range/all, and deferred enable when NIXLF is not initialized.
- Negative tests should cover unsupported feature masks, profiles without DMAC, invalid interfaces, uninitialized VF requests, missing NIXLF for RX, and CN20K keyword sizing.
