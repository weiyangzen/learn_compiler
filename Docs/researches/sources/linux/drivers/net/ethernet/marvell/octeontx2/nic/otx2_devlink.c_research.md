# Research: sources/linux/drivers/net/ethernet/marvell/octeontx2/nic/otx2_devlink.c

## Purpose

`otx2_devlink.c` registers devlink support for the RVU NIC and exposes runtime driver parameters that control MCAM ntuple entry count and unicast filter count. When eswitch support is compiled in, it also provides devlink eswitch mode get/set handlers for legacy and switchdev modes.

## Important APIs and Data Structures

`otx2_register_dl` and `otx2_unregister_dl` are the exported lifecycle APIs. They allocate/free a devlink instance, connect it to `struct otx2_devlink`, and register/unregister driver parameters.

The driver parameters are `mcam_count` and `unicast_filter_count`. `mcam_count` is a `u16` runtime parameter backed by `flow_cfg->ntuple_cnt` and MCAM allocation. `unicast_filter_count` is a `u8` runtime parameter backed by `flow_cfg->ucast_flt_cnt` and default MCAM entry reinitialization.

Validation functions protect against changing counts before `flow_cfg` exists, changing counts while active rules exist, and changing unicast filter count when hardware support is missing.

With `CONFIG_RVU_ESWITCH`, `otx2_devlink_eswitch_mode_get` and `otx2_devlink_eswitch_mode_set` use `pfvf->esw_mode`, `otx2_rep_dev`, `rvu_rep_create`, and `rvu_rep_destroy`.

## Control Flow

Registration calls `devlink_alloc`, stores the private `struct otx2_devlink`, saves the pointer in `pfvf->dl`, registers parameters, then calls `devlink_register`.

Changing `mcam_count` validates that no active flows exist, stores the requested ntuple count, and calls `otx2_alloc_mcam_entries` to replace the ntuple MCAM allocation.

Changing `unicast_filter_count` validates support and absence of active rules, updates the count, deletes all MCAM flows, and reinitializes the MCAM entry layout through `otx2_mcam_entry_init`.

Eswitch mode changes reject non-representor devices, no-op if unchanged, create representors for switchdev mode, destroy representors for legacy mode, and update `pfvf->esw_mode` only on success.

## Dependencies

The file includes `otx2_common.h`, which brings in devlink, flow configuration, representor declarations, and MCAM APIs. It depends on the Linux devlink parameter API and netlink extended acknowledgments for user-visible validation errors.

## Integration Points

`otx2_pf.c` calls `otx2_register_dl` after netdev, tc, MCAM, and ethtool setup and calls `otx2_unregister_dl` during remove and probe-error cleanup. `otx2_flows.c` implements the MCAM allocation and deletion behavior used by the parameters. The devlink private object is declared in `otx2_devlink.h` and stored in `otx2_nic`.

## Risks

The `unicast_filter_count` setter assumes `pfvf->flow_cfg` exists; validation enforces this, but direct internal misuse would be unsafe. Reinitializing MCAM entries is disruptive because it deletes active flow state, so the active-rule validation must stay aligned with all flow users. Parameter get returns `flow_cfg->max_flows` for `mcam_count`, which is the allocated count rather than the requested `ntuple_cnt`, so users can observe partial allocation.

## Test and Build Signals

Build signals include devlink-enabled kernel builds and, separately, `CONFIG_RVU_ESWITCH` builds. Runtime signals include devlink parameter registration during PF probe, clean unregister on remove, rejection of count changes while `flow_cfg->nr_flows` is nonzero, successful MCAM reallocation for `mcam_count`, successful default MCAM reinitialization for unicast filter count, and correct eswitch mode transitions on representor-capable devices.
