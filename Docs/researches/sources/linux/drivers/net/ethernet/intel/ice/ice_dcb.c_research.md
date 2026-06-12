# Research: sources/linux/drivers/net/ethernet/intel/ice/ice_dcb.c

## Purpose

`ice_dcb.c` implements firmware-facing Data Center Bridging logic for the ICE driver. It sends LLDP/DCBX Admin Queue commands, parses IEEE and CEE LLDP MIB payloads into `struct ice_dcbx_cfg`, builds local MIB payloads from driver DCB configuration, initializes DCB state from firmware, reacts to MIB change events at the data-conversion layer, and updates scheduler TC tree state from port ETS queries.

## Important APIs and Data Structures

- Public AQ/DCB APIs: `ice_aq_get_dcb_cfg()`, `ice_get_dcb_cfg()`, `ice_set_dcb_cfg()`, `ice_get_dcb_cfg_from_mib_change()`, `ice_init_dcb()`, `ice_cfg_lldp_mib_change()`, `ice_aq_set_pfc_mode()`, `ice_aq_start_lldp()`, `ice_aq_stop_lldp()`, `ice_aq_start_stop_dcbx()`, and `ice_query_port_ets()`.
- Private AQ wrappers include `ice_aq_get_lldp_mib()`, `ice_aq_cfg_lldp_mib_change()`, `ice_aq_get_cee_dcb_cfg()`, `ice_aq_set_lldp_mib()` through visible call use, and `ice_aq_query_port_ets()`.
- TLV parsing uses `struct ice_lldp_org_tlv`, `struct ice_cee_feat_tlv`, `struct ice_cee_app_prio`, and `struct ice_aqc_get_cee_dcb_cfg_resp`.
- Config output is stored in `struct ice_dcbx_cfg`, especially `etscfg`, `etsrec`, `pfc`, `app[]`, `dscp_map[]`, `dcbx_mode`, `app_mode`, and `pfc_mode`.

## Control Flow

For reading configuration, `ice_get_dcb_cfg()` first tries the firmware CEE operational command. If CEE succeeds, it fetches local/remote MIBs in CEE context and converts the CEE response with `ice_cee_to_dcb_cfg()`. If CEE is not present (`ENOENT`), it switches to IEEE mode and fetches local and remote IEEE LLDP MIBs with `ice_get_ieee_or_cee_dcb_cfg()`. `ice_aq_get_dcb_cfg()` allocates an LLDPDU buffer, retrieves the MIB, then calls `ice_lldp_to_dcb_cfg()` to walk LLDP TLVs.

TLV parsing starts after the Ethernet header, iterates TLVs until END or LLDPDU limit, dispatches organization-specific TLVs by OUI, then parses IEEE ETS/PFC/APP or CEE PG/PFC/APP sub-TLVs into the DCB config. CEE firmware responses are normalized into IEEE-like internal DCB config by `ice_cee_to_dcb_cfg()`.

For writing configuration, `ice_set_dcb_cfg()` converts `local_dcbx_cfg` into LLDP MIB bytes with `ice_dcb_cfg_to_lldp()`. That helper emits either IEEE TLVs or DSCP-specific TLVs depending on `pfc_mode`, then sends the MIB to firmware via Admin Queue.

Initialization in `ice_init_dcb()` checks DCB capability, reads firmware DCBX status, fetches configuration if DCBX is active or starting, marks software LLDP mode when firmware support is unavailable, and optionally enables MIB change events. `ice_cfg_lldp_mib_change()` toggles firmware event posting and updates `is_sw_lldp`.

Scheduler integration uses `ice_query_port_ets()`, which locks `sched_lock`, sends a port ETS query, and calls `ice_update_port_tc_tree_cfg()` to mark missing TC scheduler nodes unused or add new nodes queried by TEID.

## Dependencies

- Includes `ice_common.h`, `ice_sched.h`, and `ice_dcb.h`.
- Uses Admin Queue descriptor helpers from control queue code, `ice_aq_send_cmd()`, firmware opcode structures from `ice_adminq_cmd.h`, register access through `rd32`, and scheduler helpers such as `ice_sched_query_elem()`, `ice_sched_add_node()`, and `ice_sched_find_node_by_teid()`.
- Uses kernel endian conversion, bitfield macros, `devm_kzalloc()`, `devm_kfree()`, and Ethernet protocol constants including FCoE/FIP/iSCSI.

## Integration Points

- `ice_dcb_lib.c` calls `ice_init_dcb()`, `ice_set_dcb_cfg()`, `ice_get_dcb_cfg()`, `ice_query_port_ets()`, and `ice_get_dcb_cfg_from_mib_change()` while applying PF/VSI DCB state.
- DCB netlink operations modify desired config and use this file indirectly via `ice_pf_dcb_cfg()`.
- Firmware LLDP MIB change events pass through AdminQ receive handling, then are parsed here.
- Scheduler state is updated so TC nodes in the software tree match firmware-reported ETS topology.

## Risks

- TLV parsing is pointer/length-sensitive. The main loop enforces LLDPDU size, but individual sub-TLV parsers assume enough bytes for expected layouts.
- IEEE APP parsing caps `numapps` at `ICE_DCBX_MAX_APPS`; extra application TLVs are ignored.
- CEE conversion derives some application protocol IDs from desired or remote config, which can affect iSCSI port handling.
- `ice_set_dcb_cfg()` trusts the current `local_dcbx_cfg`; invalid bandwidth or non-contiguous TC checks are handled in higher layers.
- MIB change processing distinguishes pending and non-pending events; incorrect pending handling can apply stale firmware data or miss an execute-pending command.

## Test and Build Signals

- Compile requires `CONFIG_DCB` call sites for full LLDP/DCBX controls; the header provides stubs when DCB is off for selected APIs.
- Runtime signals include successful AQ LLDP MIB get/set, CEE fallback to IEEE via `LIBIE_AQ_RC_ENOENT`, and successful port ETS query.
- Useful tests cover IEEE TLV parse/build round trips, CEE operational conversion, DSCP TLV generation, LLDP MIB change event parsing, and scheduler TC tree update after ETS query.
