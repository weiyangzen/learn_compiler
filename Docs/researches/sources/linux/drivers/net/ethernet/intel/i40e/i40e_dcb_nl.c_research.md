# Research: sources/linux/drivers/net/ethernet/intel/i40e/i40e_dcb_nl.c

## Purpose
`i40e_dcb_nl.c` connects i40e DCB state to the Linux DCB netlink interface when `CONFIG_I40E_DCB` is enabled. It implements IEEE and CEE DCBNL callbacks for querying and changing ETS, PFC, application priority, DCBX mode, capabilities, and per-VSI application table synchronization.

## Important APIs and Data Structures
- The central exported setup/sync APIs are `i40e_dcbnl_setup`, `i40e_dcbnl_set_all`, and `i40e_dcbnl_flush_apps`.
- IEEE callbacks include `i40e_dcbnl_ieee_getets`, `i40e_dcbnl_ieee_getpfc`, `i40e_dcbnl_ieee_setets`, `i40e_dcbnl_ieee_setpfc`, `i40e_dcbnl_ieee_setapp`, and `i40e_dcbnl_ieee_delapp`.
- CEE/legacy callbacks include state, PG, BWG, PFC, capability, app, and DCBX mode accessors registered in `dcbnl_ops`.
- The file moves data among `struct ieee_ets`, `struct ieee_pfc`, `struct dcb_app`, `struct i40e_dcbx_config`, `struct i40e_dcb_app_priority_table`, `struct i40e_pf`, and `struct i40e_vsi`.
- `pf->tmp_cfg` is used as a staging copy before committing settings through `i40e_hw_dcb_config`.

## Control Flow
- `i40e_dcbnl_setup` attaches `dcbnl_ops` to the netdev when the PF is DCB-capable and calls `i40e_dcbnl_set_all` to publish initial firmware-negotiated APP TLVs.
- IEEE getters copy local DCBX ETS/PFC fields into kernel DCBNL structures after checking IEEE capability.
- IEEE setters reject firmware-managed LLDP mode, copy the current local config into `pf->tmp_cfg`, update the requested portion, and commit with `i40e_hw_dcb_config`.
- IEEE app set/delete also update the kernel DCB application table through `dcb_ieee_setapp`/`dcb_ieee_delapp` and keep at least one firmware-required application in the driver config.
- CEE callbacks expose or stage priority-group and PFC settings, then `i40e_dcbnl_cee_set_all` commits the staged config.
- `i40e_dcbnl_setdcbx` allows switching between host-managed IEEE and CEE modes, but rejects firmware-managed mode and simultaneous IEEE+CEE.
- `i40e_dcbnl_set_all` skips host-managed and disabled DCB, then installs APP TLVs only when their mapped traffic class is enabled on the VSI and not blocked by MFP/iSCSI constraints.
- `i40e_dcbnl_flush_apps` compares old and new DCB configs and deletes removed APPs from every VSI netdev.

## Dependencies
- Compiled only under `CONFIG_I40E_DCB`.
- Includes `<net/dcbnl.h>` and `i40e.h`.
- Uses netlink DCB APIs such as `dcb_ieee_setapp`, `dcb_ieee_delapp`, `dcb_getapp`, and `dcbnl_ieee_notify`.
- Depends on i40e helpers and state including `i40e_netdev_to_pf`, `i40e_hw_dcb_config`, `i40e_is_sw_dcb`, `i40e_pf_for_each_vsi`, PF flags, VF/MFP capability bits, and hardware stats.

## Integration Points
- User space DCB tools reach this file through `net_device->dcbnl_ops`.
- Hardware updates are delegated to `i40e_hw_dcb_config`, which integrates with the lower-level DCB code and device reset/reconfiguration paths.
- APP table synchronization coordinates firmware-negotiated DCB state with Linux per-netdev DCB application tables.
- Debugfs LLDP start/stop paths can alter `pf->dcbx_cap`, which directly changes which callbacks accept writes.

## Risks
- Capability gating is central: incorrect `pf->dcbx_cap` can expose writes while firmware LLDP owns negotiation or hide valid host-managed operations.
- `pf->tmp_cfg` is mutable staging state shared across multiple CEE setters before `setall`; callers depend on DCBNL call ordering.
- IEEE app deletion keeps the first application for firmware, so user-visible delete success may not remove all internal firmware APP state.
- Some CEE Rx operations are explicitly unsupported and only log debug output, which can surprise callers expecting symmetric Tx/Rx behavior.
- `i40e_dcbnl_ieee_getets` fills `reco_prio_tc` from `etscfg.prioritytable` rather than `etsrec.prioritytable`, which is a detail worth preserving or reviewing during changes.

## Test/Build Signals
- Build coverage requires `CONFIG_I40E_DCB` and successful registration of the `dcbnl_rtnl_ops` structure against current kernel DCBNL callback signatures.
- Runtime tests should cover IEEE get/set ETS/PFC, app add/delete, CEE staging plus `setall`, DCBX mode switching, firmware-managed rejection paths, and APP flush propagation to multiple VSIs.
- Useful signals are DCBNL return codes, `dev_info` messages from failed `i40e_hw_dcb_config`, netlink notifications, and per-priority PFC request/indication counters.
