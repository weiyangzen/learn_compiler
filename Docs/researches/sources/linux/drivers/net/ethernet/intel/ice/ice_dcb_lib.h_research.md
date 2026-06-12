# Research: sources/linux/drivers/net/ethernet/intel/ice/ice_dcb_lib.h

## Purpose

`ice_dcb_lib.h` declares the PF/VSI DCB library interface and supplies inline helpers or stubs for DCB-enabled and DCB-disabled builds. It is the driver-internal contract for DCB initialization, reconfiguration, ring TC mapping, transmit VLAN priority handling, statistics, and auxiliary QoS export.

## Important APIs and Data Structures

- DCB-enabled constants: `ICE_TC_MAX_BW`, `ICE_DCB_HW_CHG_RST`, `ICE_DCB_NO_HW_CHG`, and `ICE_DCB_HW_CHG`.
- Declared APIs include `ice_dcb_rebuild()`, `ice_dcb_sw_dflt_cfg()`, `ice_dcb_get_num_tc()`, `ice_vsi_set_dcb_tc_cfg()`, `ice_is_pfc_causing_hung_q()`, `ice_dcb_get_tc()`, `ice_pf_dcb_cfg()`, `ice_dcb_bwchk()`, `ice_pf_dcb_recfg()`, `ice_vsi_cfg_dcb_rings()`, `ice_init_pf_dcb()`, `ice_update_dcb_stats()`, `ice_tx_prepare_vlan_flags_dcb()`, `ice_setup_dcb_qos_info()`, and `ice_dcb_process_lldp_set_mib_change()`.
- Inline helpers: `ice_find_q_in_range()`, `ice_set_cgd_num()`, `ice_is_dcb_active()`, and `ice_get_pfc_mode()`.
- Stub implementations under `!CONFIG_DCB` set one-TC defaults, return `-EOPNOTSUPP` for DCB configuration, and make datapath helpers no-ops.

## Control Flow

The header participates in build-time control flow via `#ifdef CONFIG_DCB`. In DCB builds, callers link to `ice_dcb_lib.c`. In non-DCB builds, inline functions preserve basic one-TC behavior and avoid calling missing DCB implementation code.

## Dependencies

- Includes `ice.h`, `ice_base.h`, and `ice_lib.h`, exposing broad PF/VSI/ring driver structures.
- The full API references `struct ice_pf`, `struct ice_vsi`, `struct ice_dcbx_cfg`, `struct ice_tx_ring`, `struct ice_tx_buf`, `struct ice_tlan_ctx`, `struct iidc_rdma_qos_params`, and `struct ice_rq_event_info`.
- Uses `CONFIG_DCB` to select real implementation versus stubs.

## Integration Points

- Included by DCB netlink, main PF/VSI setup paths, transmit datapath code, reset handling, and RDMA auxiliary integration.
- Provides the common `ice_is_dcb_active()` and `ice_get_pfc_mode()` checks used outside the DCB implementation file.
- The non-DCB stubs allow generic ICE code to call DCB hooks unconditionally.

## Risks

- Stub behavior must stay semantically compatible with non-DCB expectations; returning success in too many places could hide missing DCB functionality.
- `ice_is_dcb_active()` treats firmware LLDP agent and software DCB enable flags as active signals, which may be broader than "multi-TC currently enabled."
- `ice_set_cgd_num()` is a no-op without DCB, so context setup code must not rely on CGD being meaningful when DCB is disabled.
- Header includes are broad and can increase coupling or rebuild surface.

## Test and Build Signals

- Build both `CONFIG_DCB=y` and `CONFIG_DCB=n`; the latter should still compile all callers through inline stubs.
- Functional signals are mainly indirect: one-TC default behavior without DCB, DCB init success with DCB, and correct transmit/ring TC markings when enabled.
