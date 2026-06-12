# Research: sources/linux/drivers/net/ethernet/intel/ice/ice_dcb_lib.c

## Purpose

`ice_dcb_lib.c` is the PF/VSI DCB integration layer. It converts DCBX configuration into enabled TC maps, applies DCB changes to PF and channel VSIs, coordinates resets and RTNL locking, updates DCB statistics and transmit VLAN priorities, initializes DCB mode, exports QoS data to auxiliary RDMA devices, and handles LLDP MIB change events at the driver-policy level.

## Important APIs and Data Structures

- Public helpers: `ice_dcb_get_num_tc()`, `ice_vsi_set_dcb_tc_cfg()`, `ice_dcb_get_tc()`, `ice_vsi_cfg_dcb_rings()`, `ice_dcb_bwchk()`, `ice_pf_dcb_cfg()`, `ice_dcb_rebuild()`, `ice_dcb_sw_dflt_cfg()`, `ice_pf_dcb_recfg()`, `ice_init_pf_dcb()`, `ice_update_dcb_stats()`, `ice_tx_prepare_vlan_flags_dcb()`, `ice_setup_dcb_qos_info()`, and `ice_dcb_process_lldp_set_mib_change()`.
- Local helpers compute enabled TC bitmaps, detect first drop TC, test TC contiguity, apply default/non-contiguous configs, enable/disable affected VSIs, and compare old/new DCB configs.
- Key state lives in `struct ice_pf`, `struct ice_vsi`, `struct ice_port_info`, `struct ice_dcbx_cfg`, `struct ice_aqc_port_ets_elem`, and `struct iidc_rdma_qos_params`.

## Control Flow

Initialization starts with `ice_init_pf_dcb()`. It calls firmware DCB initialization, switches to software LLDP/DCBX mode when firmware LLDP is disabled, sets VLAN PFC mode, applies a default DCB config if needed, enables Rx LLDP delivery to software, or otherwise records firmware-managed DCBX capability and applies the initial firmware config through `ice_dcb_init_cfg()`.

Configuration changes enter `ice_pf_dcb_cfg()`. It decides whether hardware changes imply reset, toggles `ICE_FLAG_DCB_ENA` based on TC count, rejects custom Tx scheduler conflicts, validates bandwidth, stores the old config, notifies auxiliary RDMA before TC changes, optionally takes RTNL, disables affected VSIs, updates local config and ETS recommendation, pushes MIB to firmware only in software LLDP mode, queries port ETS, runs `ice_pf_dcb_recfg()`, then re-enables VSIs.

`ice_pf_dcb_recfg()` iterates VSIs, computes each TC map, handles non-contiguous TC fallback for the PF VSI, calls `ice_vsi_cfg_tc()`, remaps rings/vectors, updates DCBNL app state for PF VSI, and notifies auxiliary RDMA after TC changes.

LLDP MIB changes enter `ice_dcb_process_lldp_set_mib_change()`. It filters unsupported, host-mode, non-nearest-bridge, and remote events; snapshots old config; obtains new config from the pending event or firmware; compares for meaningful changes; flushes removed netlink apps; toggles DCB enable state; executes pending MIB when required; disables VSIs under RTNL; queries ETS; reconfigures PF DCB; and ensures pending events are executed even on some exits.

## Dependencies

- Includes `ice_dcb_lib.h`, `ice_dcb_nl.h`, and `devlink/devlink.h`.
- Calls firmware DCB APIs from `ice_dcb.c`, netlink app sync from `ice_dcb_nl.c`, VSI and ring helpers from ICE core, devlink rate tree teardown, RDMA auxiliary event delivery, scheduler ETS query, and hardware stats register helpers.
- Uses kernel synchronization (`mutex`, RTNL), bit operations, VLAN priority macros, and network device state helpers indirectly through VSI functions.

## Integration Points

- DCBNL callbacks call `ice_pf_dcb_cfg()`, `ice_dcb_bwchk()`, and `ice_dcb_sw_dflt_cfg()`.
- TX datapath calls `ice_tx_prepare_vlan_flags_dcb()` to insert 802.1p priority when DCB is enabled.
- Tx timeout diagnostics call `ice_is_pfc_causing_hung_q()` to distinguish PFC storms from ordinary queue hangs.
- RDMA auxiliary integration receives QoS info and before/after TC change events.
- Reset/rebuild paths call `ice_dcb_rebuild()` to restore DCB state after hardware reset.

## Risks

- DCB reconfiguration touches firmware config, scheduler topology, netdev/VSI state, DCBNL app tables, and auxiliary drivers; partial failure can leave software and firmware views out of sync.
- Locking is subtle: callers pass `locked` to indicate RTNL or auxiliary lock state, while `tc_mutex` and scheduler locks are also involved.
- Non-contiguous TC fallback intentionally rewrites local DCB config to default TC0 behavior; this can surprise users but prevents unsupported TC layouts.
- `ice_is_pfc_causing_hung_q()` infers the hung queue TC from queue offsets and checks XOFF counter deltas; stale stats or unusual queue layout can affect diagnosis.
- DSCP/VLAN PFC mode affects how DCBNL and LLDP MIBs interpret priority/TC mappings.

## Test and Build Signals

- Requires `CONFIG_DCB` for full implementation; stubs in `ice_dcb_lib.h` cover non-DCB builds.
- Runtime signals include DCB init logs, successful `ice_query_port_ets()`, DCBNL app notifications, RDMA TC-change events, and updated priority pause counters.
- Tests should cover firmware LLDP mode, software LLDP mode, non-contiguous TC input, bandwidth sum validation, PF/channel VSI TC mapping, reset rebuild, and MIB change event processing.
