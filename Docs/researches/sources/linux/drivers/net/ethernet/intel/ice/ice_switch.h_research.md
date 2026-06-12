# Research: sources/linux/drivers/net/ethernet/intel/ice/ice_switch.h

## Purpose

`ice_switch.h` declares the ICE switch programming interface and the data models shared by switch-rule callers and `ice_switch.c`. It defines constants, lookup types, filter descriptors, advanced-rule descriptors, recipe bookkeeping structures, VSI-list maps, and exported functions for VSI lifecycle, filter programming, promiscuous/default forwarding, recipe Admin Queue commands, resource counters, and reset replay.

The header is the contract between the ICE switch implementation and the rest of the driver. Callers use these structures to describe what packets should match, what action hardware should take, and which VSI, queue, recipe, or resource should be affected.

## Important APIs and Data Structures

Important constants include `ICE_SW_CFG_MAX_BUF_LEN`, invalid IDs such as `ICE_DFLT_VSI_INVAL`, `ICE_VSI_INVAL_ID`, and `ICE_INVAL_Q_HANDLE`, filter direction bits `ICE_FLTR_RX`, `ICE_FLTR_TX`, and `ICE_FLTR_TX_ONLY`, switch profile IDs for GTP and PFCP profiles, switch-rule size helper macros, and `DUMMY_ETH_HDR_LEN`.

`struct ice_vsi_ctx` represents a VSI for add, update, free, and cached lookup operations. It stores the hardware VSI number, allocation counts, firmware VSI properties, scheduler information, VF/pool metadata, and per-traffic-class LAN/RDMA queue context pointers.

`enum ice_sw_lkup_type` defines hardware recipe IDs for built-in switch lookups: ethertype, MAC, MAC plus VLAN, promiscuous, VLAN, default VSI, ethertype plus MAC, promiscuous plus VLAN, and a sentinel `ICE_SW_LKUP_LAST`. `enum ice_src_id` identifies whether a filter source is unknown, VSI, queue, or logical port.

`struct ice_fltr_info` is the main simple-filter descriptor. It contains lookup type, forwarding action, firmware rule ID, direction flags, source ID/source value, lookup-specific union data for MAC, MAC/VLAN, VLAN, or ethertype/MAC matches, action-specific forwarding IDs, software VSI handle, queue-group size, and computed loopback/LAN-enable flags.

Advanced rule types include `struct ice_adv_lkup_elem`, which carries a protocol type plus header and mask unions; `struct ice_sw_act_ctrl`, which describes source and forwarding action for advanced rules; `struct ice_adv_rule_flags_info`, which optionally overrides LAN/LB action flags; and `struct ice_adv_rule_info`, which combines tunnel type, VLAN type, firmware rule ID, priority, pass-L2 flags, source VSI, action control, and flag overrides.

Recipe and bookkeeping structures include `struct ice_sw_recipe` for recipe metadata, extraction words, masks, recipe bitmaps, filter lists, replay lists, profile associations, result indexes, priority, pass-L2 flags, and lookup extensions; `struct ice_vsi_list_map_info` for firmware VSI-list ID to software VSI bitmap mapping; `struct ice_fltr_list_entry` as caller/list status wrapper; `struct ice_fltr_mgmt_list_entry` for programmed simple-rule tracking; and `struct ice_adv_fltr_mgmt_list_entry` for programmed advanced-rule tracking.

`enum ice_promisc_flags` exposes individual Rx/Tx unicast, multicast, broadcast, and VLAN promiscuous mode bits.

## Control Flow

The header separates the public control surface into functional groups. VSI functions create, update, free, validate, retrieve, and clear cached VSI contexts. Switch configuration functions initialize port/switch state from firmware.

Filter programming flows through list-based APIs. Callers build `struct ice_fltr_list_entry` objects in a `list_head`, populate `fltr_info`, and pass the list to add/remove APIs for MAC, VLAN, or ethertype/MAC filters. The implementation writes per-entry status back into `ice_fltr_list_entry.status`.

Default-VSI and promiscuous control flows are parameterized by VSI handle, direction or promiscuous mask, and optional VLAN ID. These APIs build the needed internal filter entries in the implementation.

Advanced-rule flow starts with caller-provided `ice_adv_lkup_elem` arrays and `ice_adv_rule_info`. `ice_add_adv_rule` returns `ice_rule_query_data`, which contains recipe ID, rule ID, and VSI handle. Later removal can use `ice_rem_adv_rule_by_id` with that query data.

Recipe Admin Queue helpers expose lower-level recipe operations: add/get recipe, map/get recipe-to-profile, update a lookup index in a default recipe, allocate a recipe ID, initialize recipe-reuse support, and alter VLAN protocol ID handling for double VLAN mode.

Replay flow is exposed through `ice_replay_vsi_all_fltr`, which restores saved rules for a VSI, and `ice_rm_all_sw_replay_rule_info`, which deletes replay bookkeeping.

## Dependencies

The header includes `ice_common.h`, which supplies shared ICE hardware types, Admin Queue structs, protocol header unions, action enums, tunnel enums, field-vector constants, bitmap sizes, list/mutex types, and helper declarations used by the structures here.

The structure definitions depend on Linux kernel primitives such as `struct list_head`, `DECLARE_BITMAP`, fixed-width integer types, bit macros, and flexible-array sizing helpers.

The declarations depend on external driver types including `struct ice_hw`, `struct ice_port_info`, `struct ice_sq_cd`, `struct ice_aqc_recipe_data_elem`, `struct ice_q_ctx`, `struct ice_aqc_vsi_props`, and `struct ice_sched_vsi_info`.

## Integration Points

This header is consumed by modules that need to program switch hardware through a stable ICE driver abstraction. Higher-level VSI setup and teardown code integrates through `ice_add_vsi`, `ice_free_vsi`, `ice_update_vsi`, `ice_remove_vsi_fltr`, and `ice_get_hw_vsi_num`.

Network address and VLAN management code integrates through `ice_add_mac`, `ice_remove_mac`, `ice_add_vlan`, `ice_remove_vlan`, and `ice_vlan_fltr_exist`.

Promiscuous mode and default forwarding code integrates through `ice_set_vsi_promisc`, `ice_clear_vsi_promisc`, `ice_set_vlan_vsi_promisc`, `ice_cfg_dflt_vsi`, and `ice_check_if_dflt_vsi`.

Flow or tunnel-rule users integrate through `ice_adv_lkup_elem`, the metadata helper functions, `ice_add_adv_rule`, and `ice_rem_adv_rule_by_id`.

Low-level package/profile/recipe management integrates through the recipe Admin Queue wrappers and `ice_change_proto_id_to_dvm`.

## Risks

Many structures contain unions and bitfields whose valid member depends on enum fields such as `lkup_type` and `fltr_act`. Callers must zero-initialize descriptors and populate only the matching union members; otherwise equality checks and firmware rule generation can observe stale bytes.

`enum ice_sw_lkup_type` values are hardware recipe IDs, so renumbering or inserting values would be a hardware ABI break. New lookup types must be added with care and with matching implementation support in switch-rule generation, VSI-list allocation, removal, replay, and recipe bookkeeping.

`struct ice_vsi_ctx` owns devm-managed queue context pointers per traffic class. Callers must treat cached contexts as implementation-owned and use the exported lifecycle helpers rather than freeing or overwriting nested pointers directly.

Advanced lookup masks are word based and tied to protocol header union layout and implementation offset tables. Adding a new protocol header type requires updating the implementation tables and dummy-packet handling, not just adding enum usage.

The API exposes both high-level filter operations and low-level recipe/Admin Queue helpers. Mixing these without respecting software bookkeeping can desynchronize firmware rules from `recp_list`, VSI-list maps, or replay lists.

## Test and Build Signals

Build signals include successful compilation of all ICE objects including this header, no missing type definitions from `ice_common.h`, and no structure-size or bitfield warnings in switch-rule buffer construction.

Functional signals come from callers successfully adding, updating, replaying, and removing VSI filters using the declared APIs. The important observable outcomes are correct traffic steering, no stale filters after VSI teardown, correct promiscuous/default behavior, correct advanced-rule removal by returned IDs, and clean reset replay.

Header-specific review should verify that every exported declaration has a matching implementation in `ice_switch.c`, every data structure field used by callers is documented or inferable from enum/action context, and additions to lookup types or advanced protocol fields are paired with implementation changes.
