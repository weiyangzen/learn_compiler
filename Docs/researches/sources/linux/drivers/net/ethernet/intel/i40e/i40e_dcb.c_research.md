# Research: sources/linux/drivers/net/ethernet/intel/i40e/i40e_dcb.c

## Purpose
`i40e_dcb.c` implements the low-level Data Center Bridging path for the i40e driver. It translates firmware LLDP MIB data into `struct i40e_dcbx_config`, converts software DCB configuration back into IEEE LLDP TLVs, initializes DCB from firmware/NVM LLDP state, and programs receive-side DCB hardware registers for traffic classes, PFC, ETS bandwidth, priority mapping, and packet buffer watermarks.

## Important APIs and Data Structures
- Public DCB discovery/configuration APIs are `i40e_get_dcbx_status`, `i40e_lldp_to_dcb_config`, `i40e_aq_get_dcb_config`, `i40e_get_dcb_config`, `i40e_init_dcb`, `i40e_get_fw_lldp_status`, `i40e_set_dcb_config`, `i40e_dcb_config_to_lldp`, and `i40e_read_lldp_cfg`.
- Public hardware programming helpers include `i40e_dcb_hw_rx_fifo_config`, `i40e_dcb_hw_rx_cmd_monitor_config`, `i40e_dcb_hw_pfc_config`, `i40e_dcb_hw_set_num_tc`, `i40e_dcb_hw_rx_ets_bw_config`, `i40e_dcb_hw_rx_up2tc_config`, `i40e_dcb_hw_calculate_pool_sizes`, and `i40e_dcb_hw_rx_pb_config`.
- It consumes the packed LLDP/CEE structures and constants from `i40e_dcb.h`, especially `struct i40e_lldp_org_tlv`, `struct i40e_cee_feat_tlv`, `struct i40e_rx_pb_config`, and DCBX/TLV masks.
- It stores parsed state in `hw->local_dcbx_config`, `hw->remote_dcbx_config`, and `hw->desired_dcbx_config`, which are `struct i40e_dcbx_config` instances defined outside this file.

## Control Flow
- Firmware status starts in `i40e_init_dcb`: it rejects non-DCB-capable hardware, reads LLDP admin status either from persistent LLDP NVM module data or `i40e_read_lldp_cfg`, checks `I40E_PRTDCB_GENS`, fetches DCB config if negotiation is done or in progress, and optionally enables LLDP MIB change events.
- LLDP parsing begins at `i40e_lldp_to_dcb_config`, which skips the Ethernet header, walks LLDP TLVs until end or `I40E_LLDPDU_SIZE`, and dispatches organization TLVs to IEEE or CEE parsers by OUI.
- IEEE parsing is split by subtype into ETS config, ETS recommendation, PFC config, and application priority parsers; CEE parsing first validates the CEE subtype and then iterates up to `I40E_CEE_MAX_FEAT_TYPE` feature TLVs.
- `i40e_get_dcb_config` chooses firmware access strategy based on MAC type and firmware version: older XL710 firmware uses IEEE only, XL710 4.33 uses the v1 CEE response layout, newer firmware uses the current CEE response layout, and CEE `ENOENT` falls back to IEEE LLDP MIBs.
- `i40e_set_dcb_config` serializes `hw->local_dcbx_config` into LLDP TLVs with `i40e_dcb_config_to_lldp` and pushes the generated MIB through `i40e_aq_set_lldp_mib`.
- Hardware programming helpers are direct register read/modify/write routines. Packet buffer programming in `i40e_dcb_hw_rx_pb_config` intentionally writes decreasing watermarks before pool sizes and increasing watermarks after pool sizes.

## Dependencies
- Includes `linux/bitfield.h`, `i40e_adminq.h`, `i40e_alloc.h`, `i40e_dcb.h`, and `i40e_prototype.h`.
- Relies on AdminQ helpers such as `i40e_aq_get_lldp_mib`, `i40e_aq_get_cee_dcb_config`, `i40e_aq_set_lldp_mib`, `i40e_aq_cfg_lldp_mib_change_event`, `i40e_aq_read_nvm`, NVM acquire/release helpers, and virtual memory allocation helpers.
- Uses hardware register access via `rd32` and `wr32`, register definitions such as `I40E_PRTDCB_*` and `I40E_PRTRPB_*`, and bitfield helpers `FIELD_GET`/`FIELD_PREP`.
- Depends on endian conversion helpers for LLDP and firmware payload interpretation.

## Integration Points
- `i40e_dcb_nl.c` uses these DCB state structures indirectly through `i40e_hw_dcb_config` and DCB netlink callbacks.
- Debugfs commands in `i40e_debugfs.c` query and print local/remote DCB state and can start/stop LLDP or fetch LLDP MIBs, using the same AdminQ and configuration state.
- The driver initialization path calls `i40e_init_dcb` to populate hardware DCB state and enable LLDP change notification.
- Firmware version checks and AdminQ status values determine compatibility behavior across XL710/X722 firmware families.

## Risks
- LLDP and CEE parsers assume fixed layout and mostly trust TLV lengths after the outer LLDPDU bound check; malformed in-firmware MIBs could produce incorrect parsed state if length fields are inconsistent.
- DCB hardware register programming has ordering and link-speed assumptions. `i40e_dcb_hw_pfc_config` handles 10G and 40G paths explicitly, so other speeds rely on common TC2PFC/RUP/TCPM programming only.
- `i40e_dcb_hw_rx_up2tc_config` ORs new priority mappings into the existing register without clearing the UP2TC fields first, so callers must ensure the prior register state is suitable.
- Pool size calculation only fills `pb_cfg` when the computed shared pool is positive; otherwise it logs and leaves the destination contents unchanged.
- Firmware-version-specific CEE handling is fragile because response layout and TLV status size differ across firmware revisions.

## Test/Build Signals
- Compile coverage requires `CONFIG_I40E_DCB` consumers and the core i40e driver objects to agree on exported prototypes in `i40e_dcb.h`.
- Useful runtime signals are DCB initialization return values, AdminQ `asq_last_status`, LLDP MIB change events, negotiated local/remote DCB values, and debug output under the `I40E_DEBUG_DCB` mask.
- Hardware validation should cover IEEE and CEE modes, firmware LLDP enabled/disabled states, remote MIB absence (`LIBIE_AQ_RC_ENOENT`), software-set MIB updates, and traffic-class/PFC register programming at supported link speeds.
