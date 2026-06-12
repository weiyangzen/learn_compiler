# Research: sources/linux/drivers/net/ethernet/intel/ice/ice_ethtool_fdir.c

## Purpose

`ice_ethtool_fdir.c` bridges Linux ethtool ntuple/Rx flow classification commands and the ICE Flow Director hardware model. It validates user-provided `ethtool_rx_flow_spec` rules, converts ethtool flow types and masks into ICE flow segment definitions, creates or reuses hardware extraction profiles, writes sideband Flow Director filters through generated programming packets, lists/deletes existing rules, and replays rules after reset.

The file is specifically the ethtool-facing policy and orchestration layer. Low-level descriptor construction, packet template generation, sorted filter-list insertion, and duplicate comparisons are supplied by `ice_fdir.c` and `ice_fdir.h`.

## Important APIs and Data Structures

- `ice_get_ethtool_fdir_entry()` reads an existing ICE filter from `hw->fdir_list_head` and fills an ethtool flow spec.
- `ice_get_fdir_fltr_ids()` exports active filter IDs for `ETHTOOL_GRXCLSRLALL`.
- `ice_add_fdir_ethtool()` is the main add/update entry point from `ice_set_rxnfc()`.
- `ice_del_fdir_ethtool()` deletes an ethtool rule by location.
- `ice_fdir_write_fltr()` and `ice_fdir_write_all_fltr()` program add/remove descriptors and generated packets into the control VSI.
- `ice_fdir_replay_fltrs()`, `ice_fdir_release_flows()`, and `ice_fdir_replay_flows()` support reset/replay of software and hardware Flow Director state.
- `ice_fdir_create_dflt_rules()` creates default perfect TCP/UDP IPv4/IPv6 profiles.
- `ice_vsi_manage_fdir()` enables/disables Flow Director and tears down all software/hardware filter state on disable.
- `struct ice_fd_hw_prof` is used through `hw->fdir_prof[flow]` to track hardware profile IDs, flow segment definitions, VSI handles, and flow entry handles.
- `struct ice_rx_flow_userdef` stores optional ethtool `FLOW_EXT` flexible word match configuration.

## Control Flow

Add flow:

1. `ice_add_fdir_ethtool()` checks that Flow Director is enabled, the device is not resetting, and unsupported flow extensions such as `FLOW_MAC_EXT` are absent.
2. `ice_parse_rx_flow_user_data()` decodes optional `FLOW_EXT` raw flexible word and offset from `h_ext.data` and validates mask shape and maximum offset.
3. `ice_cfg_fdir_xtrct_seq()` allocates flow segment descriptions and validates masks by flow type.
4. Flow-specific helpers such as `ice_set_fdir_ip4_seg()`, `ice_set_fdir_ip6_seg()`, `ice_set_fdir_ip4_usr_seg()`, `ice_set_fdir_ip6_usr_seg()`, and `ice_set_ether_flow_seg()` accept only supported all-zero or all-ones masks and reject empty or unsupported partial masks.
5. `ice_fdir_set_hw_fltr_rule()` creates or reuses the hardware flow profile and entries for the main VSI, control VSI, tunnel segment, and ADQ channel VSIs.
6. The requested location is checked against `ice_get_fdir_cnt_all()`, and available capacity is checked with `ice_fdir_num_avail_fltr()`.
7. `ice_set_fdir_input_set()` translates the ethtool spec into `struct ice_fdir_fltr`, including destination action, queue, ADQ-adjusted VSI/queue, masks, VLAN extension fields, and flow type.
8. Under `hw->fdir_fltr_lock`, duplicate rules are rejected, flexible fields are copied, counters/descriptors are initialized, the rule is inserted into the software list, and `ice_fdir_write_all_fltr()` programs outer and tunnel variants.
9. On hardware programming failure, software counters and list state are rolled back.

Delete flow:

1. `ice_del_fdir_ethtool()` checks Flow Director state, reset state, and flush state.
2. Under `hw->fdir_fltr_lock`, `ice_fdir_update_list_entry()` finds the old rule, writes delete packets for all relevant variants, decrements counters, updates per-channel filter accounting, possibly removes now-unused hardware flow definitions, removes the list node, and frees the rule.

Hardware profile flow:

- `ice_fdir_set_hw_fltr_rule()` rejects changing an input set while filters of that flow exist or aRFS owns the perfect flow.
- Existing identical profiles return `-EEXIST`, which callers treat as success after freeing newly allocated segment memory.
- On partial setup failure, the function removes profile IDs and flow entries that were already installed.

Replay flow:

- `ice_fdir_release_flows()` erases hardware entries/profiles while preserving software profile metadata for replay.
- `ice_fdir_replay_flows()` rebuilds hardware profiles and entries from `hw->fdir_prof`.
- `ice_fdir_replay_fltrs()` walks the software filter list and rewrites each filter through the sideband programming path.

## Dependencies

This file includes `ice.h`, `ice_lib.h`, `ice_fdir.h`, and `ice_flow.h`. It depends on:

- Core Flow Director helpers from `ice_fdir.c`: descriptor generation, programming packet generation, counter updates, duplicate detection, filter lookup/list management, and capacity reporting.
- ICE flow profile APIs: `ice_flow_add_prof()`, `ice_flow_add_entry()`, `ice_flow_rem_entry()`, `ice_flow_rem_prof()`, `ice_flow_rem_vsi_prof()`, and `ice_rem_prof_id_flow()`.
- VSI helpers such as `ice_get_main_vsi()`, `ice_get_ctrl_vsi()`, `ice_get_hw_vsi_num()`, ADQ channel maps, and tunnel-port discovery through `ice_get_open_tunnel_port()`.
- Kernel ethtool flow specification types and helpers for ring-cookie parsing.
- Device-managed allocation APIs for profile segments and filter objects.

## Integration Points

- `ice_ethtool.c` calls this file through `ice_add_fdir_ethtool()`, `ice_del_fdir_ethtool()`, `ice_get_ethtool_fdir_entry()`, and `ice_get_fdir_fltr_ids()`.
- The software filter list in `hw->fdir_list_head`, protected by `hw->fdir_fltr_lock`, is the source of truth for ethtool listing, duplicate detection, deletion, and replay.
- The hardware profile array `hw->fdir_prof` integrates ethtool input sets with the generic ICE flow programming block.
- ADQ integration remaps queues into channel VSIs in `ice_update_ring_dest_vsi()` and counts sideband filters per channel in `ice_update_per_q_fltr()`.
- Tunnel integration programs both non-tunneled and tunneled filter variants when a tunnel port is open.
- Default perfect filters are created for TCP/UDP IPv4/IPv6 so common ntuple rules have baseline profile support.

## Risks

- Input-set consistency is strict per flow type. Attempting to add a rule with a different mask profile while existing filters are active fails; callers and tests must distinguish this from simple duplicate rule rejection.
- Only full or zero masks are supported for most fields. Partial masks return `-EOPNOTSUPP` or `-EINVAL`, and error-code consistency matters for userspace behavior.
- Hardware profile updates use device-managed allocations and explicit frees on some `-EEXIST` paths; leaks or double frees are possible if ownership expectations change.
- Software list update happens before hardware write in `ice_add_fdir_ethtool()`, then rolls back on failure. Any missed rollback leaves phantom filters visible to ethtool.
- Tunnel filters may require two hardware entries per logical rule, so capacity checks must account for open tunnel ports.
- ADQ queue remapping changes the destination VSI and queue index while preserving the original user queue. Misaccounting can route packets to the wrong channel.
- `ice_fdir_replay_flows()` uses stored profile metadata after reset; stale `fdir_seg` or VSI handle data would replay incorrect profiles.
- Several functions depend on `hw->fdir_fltr_lock`; calling list mutation helpers without the lock risks corruption.

## Test and Build Signals

- Build signals include successful compilation with ethtool ntuple support, ICE flow APIs, ADQ/channel structures, and tunnel support symbols available.
- Basic runtime tests should add, list, retrieve, update, and delete `TCP_V4_FLOW`, `UDP_V4_FLOW`, `SCTP_V4_FLOW`, `IPV4_USER_FLOW`, IPv6 equivalents, and `ETHER_FLOW` rules through `ethtool -N` and `ethtool -n`.
- Negative tests should cover unsupported partial masks, empty rules, unsupported `FLOW_MAC_EXT`, invalid flex offsets, VF queue ring cookies, rule locations beyond capacity, and duplicate rules.
- Capacity tests should compare behavior with and without an open tunnel port because one logical rule can consume one or two hardware filters.
- Reset/replay testing should add rules, trigger a PF/core/global reset path, and verify that hardware rules and ethtool listing are restored.
- ADQ testing should add rules targeting channel queue ranges and verify destination VSI/queue remapping and per-channel sideband filter counts.
