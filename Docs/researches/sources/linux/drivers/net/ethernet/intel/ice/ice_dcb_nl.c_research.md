# Research: sources/linux/drivers/net/ethernet/intel/ice/ice_dcb_nl.c

## Purpose

`ice_dcb_nl.c` implements the ICE driver's Linux DCB netlink interface. It adapts kernel `dcbnl_rtnl_ops` callbacks for IEEE 802.1Qaz and CEE operations to the driver's internal `ice_dcbx_cfg`, PF DCB reconfiguration engine, DCB app table handling, and DSCP QoS mode transitions.

## Important APIs and Data Structures

- Public setup/sync APIs: `ice_dcbnl_setup()`, `ice_dcbnl_set_all()`, and `ice_dcbnl_flush_apps()`.
- Static `dcbnl_ops` provides IEEE callbacks (`ieee_getets`, `ieee_setets`, `ieee_getpfc`, `ieee_setpfc`, `ieee_setapp`, `ieee_delapp`), CEE callbacks, capability getters, DCBX mode getters/setters, and set-all handling.
- Key kernel structures: `struct net_device`, `struct ieee_ets`, `struct ieee_pfc`, `struct dcb_app`, and `struct dcbnl_rtnl_ops`.
- Key ICE structures: `struct ice_pf`, `struct ice_vsi`, `struct ice_port_info`, and `struct ice_dcbx_cfg`.

## Control Flow

`ice_dcbnl_setup()` attaches `dcbnl_ops` to the netdev when the PF is DCB-capable, then syncs current firmware/driver APP entries to netlink with `ice_dcbnl_set_all()`.

IEEE ETS/PFC setters validate that the driver is in host-managed IEEE mode, reject bonded LAG state, lock `tc_mutex`, update `desired_dcbx_cfg`, validate bandwidth where appropriate, and call `ice_pf_dcb_cfg()`. If the lower layer reports reset-required hardware change, `ice_dcbnl_devreset()` closes/reopens the netdev after reset quiescence.

DCBX mode setting rejects firmware-managed mode changes, invalid mixed CEE/IEEE modes, missing host mode, bonded LAG, and DSCP mode. Valid changes update `pf->dcbx_cap` and local DCBX mode.

DSCP APP addition through `ice_dcbnl_setapp()` is allowed only for DSCP selector, host-managed IEEE mode, DSCP feature support, valid DSCP and TC ranges, and non-bonded state. It records the app in kernel DCB app state, switches the device from VLAN to DSCP PFC mode if needed, initializes default DSCP mapping, applies the requested DSCP-to-TC mapping, appends to `new_cfg->app`, and applies DCB config.

APP deletion removes kernel DCB app state, compacts the internal app table, clears DSCP mapping bits when relevant, and switches back to VLAN QoS default when the last DSCP mapping is deleted.

CEE callbacks stage PG/PFC settings in `desired_dcbx_cfg`, and `ice_dcbnl_cee_set_all()` commits them through `ice_pf_dcb_cfg()`.

## Dependencies

- Includes `ice.h`, `ice_dcb.h`, `ice_dcb_lib.h`, `ice_dcb_nl.h`, and `<net/dcbnl.h>`.
- Calls core DCB library functions: `ice_pf_dcb_cfg()`, `ice_dcb_bwchk()`, `ice_dcb_sw_dflt_cfg()`, and `ice_dcb_get_num_tc()` indirectly.
- Calls firmware PFC mode switch `ice_aq_set_pfc_mode()`, kernel DCB app helpers (`dcb_ieee_setapp`, `dcb_ieee_delapp`, `dcb_getapp`), and netlink notification `dcbnl_ieee_notify()`.
- Uses PF flags, LAG state, feature checks, netdev open/close/state-change helpers, and reset state polling.

## Integration Points

- Userspace tools using DCBNL/lldpad interact with this file.
- `ice_dcb_lib.c` calls `ice_dcbnl_set_all()` after PF VSI TC reconfiguration and `ice_dcbnl_flush_apps()` after LLDP-driven APP changes.
- Firmware-managed DCBX mode still publishes app information to userspace, but host changes are restricted when the firmware LLDP agent owns DCBX.
- DSCP app operations integrate with the firmware PFC mode and internal DCB config path.

## Risks

- Several setters mutate `desired_dcbx_cfg` before applying hardware changes; failed apply paths must leave a coherent desired/local relationship.
- DSCP mode transition initializes mappings with nested loops based on `max_tc`; mapping assumptions are tied to `ICE_BYTES_PER_DSCP_VAL` and DSCP count.
- `ice_dcbnl_delapp()` compacts the app table using `old_cfg->app[j + 1]`, so old/local and desired table ordering must remain aligned.
- Netdev reset through close/open is a visible disruption and occurs for reset-required DCB changes.
- DCBNL callbacks are strongly mode-dependent; userspace can receive "no hardware change" for requests that are invalid under current firmware-managed or DSCP state.

## Test and Build Signals

- Requires `CONFIG_DCB` for compilation of this implementation; header stubs handle non-DCB builds.
- Runtime tests should use DCBNL operations for IEEE ETS/PFC get/set, CEE set-all, DCBX mode changes, DSCP app add/delete, and firmware-managed restrictions.
- Signals include netlink DCB notifications, netdev reset behavior, DCB app table changes, QoS mode log messages, and successful `ice_pf_dcb_cfg()` return codes.
