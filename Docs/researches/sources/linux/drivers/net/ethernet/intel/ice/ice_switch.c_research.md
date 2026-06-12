# Research: sources/linux/drivers/net/ethernet/intel/ice/ice_switch.c

## Purpose

`ice_switch.c` implements the Intel ICE switch programming layer. It translates driver requests for VSIs, MAC/VLAN/ethertype filters, promiscuous/default forwarding, resource counters, and advanced protocol match rules into firmware Admin Queue commands. It also maintains software bookkeeping for switch recipes, firmware rule IDs, VSI-list resources, and replay data needed after reset.

The file is responsible for both simple hardware recipes, such as MAC and VLAN pruning, and dynamically constructed advanced recipes that match masked protocol words across outer, inner, tunneled, VLAN, GTP, PFCP, PPPoE, L2TPv3, and metadata fields.

## Important APIs and Data Structures

The public functions implemented here are declared in `ice_switch.h`. Important entry points include `ice_init_def_sw_recp`, `ice_get_initial_sw_cfg`, `ice_add_vsi`, `ice_free_vsi`, `ice_update_vsi`, `ice_cfg_rdma_fltr`, `ice_aq_sw_rules`, `ice_add_mac`, `ice_remove_mac`, `ice_add_vlan`, `ice_remove_vlan`, `ice_add_eth_mac`, `ice_remove_eth_mac`, `ice_cfg_dflt_vsi`, `ice_set_vsi_promisc`, `ice_clear_vsi_promisc`, `ice_set_vlan_vsi_promisc`, `ice_remove_vsi_fltr`, `ice_alloc_res_cntr`, `ice_free_res_cntr`, `ice_share_res`, `ice_add_adv_rule`, `ice_rem_adv_rule_by_id`, `ice_replay_vsi_all_fltr`, and `ice_rm_all_sw_replay_rule_info`.

The core data structures come from the header: `struct ice_vsi_ctx` stores VSI hardware context and queue context pointers, `struct ice_fltr_info` describes simple switch filters, `struct ice_fltr_mgmt_list_entry` tracks programmed simple rules, `struct ice_vsi_list_map_info` maps firmware VSI-list IDs to software VSI handles, `struct ice_adv_lkup_elem` describes advanced masked protocol lookups, `struct ice_adv_rule_info` describes advanced rule actions and metadata, `struct ice_adv_fltr_mgmt_list_entry` tracks advanced rules, and `struct ice_sw_recipe` stores recipe construction and filter lists.

Local static data includes a dummy Ethernet header for basic switch rules, many dummy packet templates and offset tables for advanced rules, `ice_dummy_pkt_profiles`, protocol-to-field-vector metadata tables, and global recipe/profile association bitmaps: `recipe_to_profile` and `profile_to_recipe`.

## Control Flow

Initialization starts with `ice_init_def_sw_recp`, which allocates `ICE_MAX_NUM_RECIPES` recipe records, initializes filter lists and locks, and stores them under `hw->switch_info->recp_list`. `ice_get_initial_sw_cfg` repeatedly calls `ice_aq_get_sw_cfg` until firmware returns all switch configuration blocks, then initializes port information for physical port entries.

VSI lifecycle flows through small Admin Queue wrappers. `ice_add_vsi` validates the software handle, calls `ice_aq_add_vsi`, and creates or updates the cached `hw->vsi_ctx` entry. `ice_free_vsi` resolves the hardware VSI number, calls `ice_aq_free_vsi`, and clears queue/context allocations. `ice_update_vsi` resolves the hardware VSI number and submits the update. `ice_cfg_rdma_fltr` copies cached queue option fields into a temporary context, toggles the PE filter bit, updates firmware, then mirrors the result into the cached context.

Simple filter creation starts in APIs such as `ice_add_mac`, `ice_add_vlan`, and `ice_add_eth_mac`. These validate lookup type, VSI handle, source ID, VLAN range, and MAC contents, then call `ice_add_rule_internal` or VLAN-specific logic. `ice_add_rule_internal` derives hardware VSI/source IDs, locks the relevant recipe list, searches for an existing rule, and either creates a new lookup rule with `ice_create_pkt_fwd_rule` or converts/extends an existing rule to a VSI list with `ice_add_update_vsi_list`.

Simple filter removal is centered on `ice_remove_rule_internal`. It finds the matching management entry, decides whether to remove the entire firmware rule or only remove one VSI from a VSI list, emits update/remove switch-rule Admin Queue commands, frees VSI-list resources when no longer needed, and removes software bookkeeping entries.

Promiscuous and default-VSI paths are thin builders around the same simple-rule engine. `ice_cfg_dflt_vsi` constructs an `ICE_SW_LKUP_DFLT` filter. `ice_set_vsi_promisc` expands a mask into separate unicast, multicast, broadcast, Rx, Tx, and VLAN-promiscuous rules. `ice_clear_vsi_promisc` searches existing promisc rules for the requested VSI and removes the matching subset.

Advanced rule creation in `ice_add_adv_rule` first counts masked words, selects an appropriate dummy packet profile, validates the forwarding action and VSI, computes source hardware VSI numbers, and calls `ice_add_adv_recipe`. Recipe creation extracts protocol/offset/mask words with `ice_fill_valid_words`, finds compatible field-vector profiles, either reuses an existing recipe through `ice_find_recp` or allocates chained recipes with `ice_add_sw_recipe`, and maps the resulting recipe bitmap to all compatible profiles. Once the recipe is available, `ice_add_adv_rule` fills a dummy packet, inserts tunnel or VLAN details, creates the firmware switch rule, and records a management entry.

Advanced rule removal by ID looks up the saved recipe/rule tuple in `ice_rem_adv_rule_by_id`, reconstructs the saved `ice_adv_rule_info`, and calls `ice_rem_adv_rule`. That function finds the matching recipe and management entry, updates VSI lists if the rule is shared by multiple VSIs, removes the firmware rule when needed, and, when recipe reuse is active and the recipe has no more rules, releases recipe resources and profile associations.

Reset recovery uses replay lists. `ice_replay_vsi_all_fltr` iterates all recipes and replays either simple filters or advanced rules for the requested VSI. `ice_rm_all_sw_replay_rule_info` deletes saved replay entries using separate cleanup paths for simple and advanced entries.

## Dependencies

This implementation includes `ice_lib.h`, `ice_switch.h`, and `ice_trace.h`. It depends heavily on Admin Queue descriptors and command opcodes, including `ice_aq_send_cmd`, `ice_fill_dflt_direct_cmd_desc`, `ice_aq_alloc_free_res`, `ice_acquire_change_lock`, and `ice_release_change_lock`.

It uses Linux kernel list, bitmap, mutex, allocation, endian, Ethernet address, and bitfield helpers, including `list_for_each_entry`, `DECLARE_BITMAP`, `set_bit`, `test_bit`, `bitmap_*`, `mutex_lock`, `devm_kzalloc`, `kzalloc`, `cpu_to_le16`, `cpu_to_be16`, `FIELD_PREP`, `is_unicast_ether_addr`, and `eth_broadcast_addr`.

Advanced recipe construction depends on switch field-vector discovery helpers and profile metadata outside this file, including `ice_get_sw_fv_bitmap`, `ice_get_sw_fv_list`, `ice_find_prot_off`, `ice_init_prof_result_bm`, `ice_get_open_tunnel_port`, and `ice_is_dvm_ena`.

## Integration Points

The file integrates with the hardware state through `struct ice_hw`, especially `hw->switch_info`, `hw->port_info`, `hw->vsi_ctx`, `hw->blk[ICE_BLK_SW]`, `hw->adminq`, `hw->flash.nvm`, `hw->evb_veb`, and `hw->recp_reuse`.

The simple filtering API is expected to be called by higher-level PF/VSI code when configuring MAC filters, VLAN pruning, ethertype filters, promiscuous modes, default VSI forwarding, bridge mode, and VSI teardown. `ice_update_sw_rule_bridge_mode` is a bridge-mode integration hook that refreshes unicast Tx rules when VEB/VEPA mode changes.

The advanced filtering API integrates with callers that provide protocol lookup arrays and action metadata, such as flow director, tunnel, or switchdev-like consumers. The returned `ice_rule_query_data` gives callers a stable recipe ID, rule ID, and VSI handle for later deletion.

The replay functions integrate with reset recovery. They assume existing replay lists contain copies of previously programmed filter information and use current hardware VSI numbers to reprogram rules after hardware state has been rebuilt.

## Risks

Bookkeeping and firmware state must stay synchronized. Several paths first program firmware and then allocate or update software structures; allocation failures after a successful Admin Queue add can leave firmware state without a corresponding management entry.

VSI-list reference counting is subtle. VLAN rules can share a single-entry VSI list across multiple VLAN filters, while MAC and advanced rules convert between single-VSI forwarding and VSI-list forwarding. Incorrect `ref_cnt`, `vsi_count`, or bitmap updates can leak VSI-list resources, remove a list still used by another rule, or leave a rule forwarding to the wrong VSI set.

Recipe reuse and chaining are complex. The static `recipe_to_profile` and `profile_to_recipe` bitmaps must reflect firmware mappings, and result-index allocation must avoid collisions across compatible profiles. Failures during recipe allocation, profile mapping, or reuse subscription need careful unwind behavior.

Advanced dummy packet selection depends on lookup metadata matching the static packet templates. A missing or inconsistent protocol offset table entry can produce `-EINVAL`/`-EIO` or program a packet that does not match the intended protocol layout.

Locking is per-recipe for filter lists, but some helper calls allocate firmware resources or update global maps while operating around those locks. Future changes need to preserve list locking and avoid lock ordering surprises with Admin Queue change locks.

Validation is uneven by entry point. Some callers must prepopulate `flag`, `src_id`, masks, VLAN type, and action fields correctly. Passing stale or partially initialized `ice_fltr_info` or `ice_adv_rule_info` can produce hard-to-debug rule mismatches because searches compare union storage and selected rule-info fields.

## Test and Build Signals

This file has no local unit tests. Practical build signals are kernel compilation of the ICE driver and sparse/compiler checks for type, endian, flexible-array, and allocation issues.

Runtime signals include successful Admin Queue command completion, `hw->switch_info->rule_cnt` and `recp_cnt` changes, debug messages under `ICE_DBG_SW`, trace events from `trace_ice_aq_sw_rules`, correct MAC/VLAN/promisc traffic behavior, successful VSI teardown without leaked filters, and reset replay restoring filters without duplicate or missing rules.

High-value test scenarios include adding/removing MAC filters for one and multiple VSIs, VLAN pruning with shared VSI lists, promiscuous mask combinations with and without VLAN IDs, bridge-mode toggling, advanced tunneled rules, rule removal by `ice_rule_query_data`, recipe reuse on supported NVM versions, and reset replay after VSI hardware numbers change.
