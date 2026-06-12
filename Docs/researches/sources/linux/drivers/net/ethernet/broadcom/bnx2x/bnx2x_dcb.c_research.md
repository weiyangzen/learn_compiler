# Research: sources/linux/drivers/net/ethernet/broadcom/bnx2x/bnx2x_dcb.c

## Purpose

This file implements Data Center Bridging and DCBX support for the Broadcom/QLogic `bnx2x` Ethernet driver. It translates firmware-negotiated LLDP/DCBX MIB data into driver state, programs Priority Flow Control and Enhanced Transmission Selection into hardware-facing link structures, coordinates TX pause/resume around reconfiguration, and exposes CEE DCB configuration and peer state through DCB netlink when `BCM_DCBNL` is enabled.

## Important APIs/Data Structures

- Public driver entry points are `bnx2x_dcbx_set_state`, `bnx2x_dcbx_init_params`, `bnx2x_dcbx_init`, `bnx2x_dcbx_set_params`, `bnx2x_dcbx_pmf_update`, `bnx2x_dcbx_stop_hw_tx`, and `bnx2x_dcbx_resume_hw_tx`.
- `bp->dcbx_port_params` is the runtime result: application priorities, PFC enable/non-pauseable mask, ETS enable, number of COS entries, COS bandwidth, strict priority, pauseability, and priority bitmasks.
- `bp->dcbx_config_params` is the administrative configuration written into the LLDP admin MIB before management firmware negotiation.
- Firmware/shared-memory structures include `struct lldp_local_mib`, `struct lldp_remote_mib`, `struct lldp_admin_mib`, `struct dcbx_features`, `struct dcbx_ets_feature`, `struct dcbx_pfc_feature`, and `struct dcbx_app_priority_feature`.
- Helper structures from `bnx2x_dcb.h`, such as `struct pg_help_data` and `struct cos_help_data`, are used to collapse application priorities and priority groups into the limited number of hardware COS entries.
- With `BCM_DCBNL`, the file exports `const struct dcbnl_rtnl_ops bnx2x_dcbnl_ops` and implements callbacks for DCB state, PG/PFC/app configuration, feature flags, CEE peer data, and application TLVs.

## Control Flow

- Initialization starts with `bnx2x_dcbx_init_params`, which seeds default CEE admin settings: DCBX version, willing bits, ETS/PFC/app enable bits, default bandwidth tables, recommendation tables, PFC bitmap, app table validity, and default priority.
- `bnx2x_dcbx_set_state` rejects DCB on E1x chips, otherwise records `bp->dcb_state` and `bp->dcbx_enabled` and logs whether DCBX is off, static, negotiated, or invalid.
- `bnx2x_dcbx_init` is the management-firmware kick path. When the function is allowed to send the admin message and DCB is enabled, it reads the LLDP parameter offset from shared memory, optionally writes the admin MIB under `HW_LOCK_RESOURCE_DCBX_ADMIN_MIB`, and sends `DRV_MSG_CODE_DCBX_ADMIN_PMF_MSG`.
- `bnx2x_dcbx_set_params` is the main state machine. On `BNX2X_DCBX_STATE_NEG_RECEIVED`, it removes old app TLVs, reads remote and local MIB data, converts negotiation results into driver state, sets the configured driver flag, re-adds DCBNL app TLVs, updates netdev traffic-class mapping, notifies other MF functions, and schedules TX stop. On `BNX2X_DCBX_STATE_TX_PAUSED`, it programs PFC, ETS, and local congestion management. On `BNX2X_DCBX_STATE_TX_RELEASED`, it notifies firmware that the PMF driver is ready and emits a CEE DCBNL notification.
- MIB reads use `bnx2x_dcbx_read_mib`, which repeatedly copies the selected local or remote MIB from shared memory until prefix and suffix sequence numbers match, or fails after `DCBX_LOCAL_MIB_MAX_TRY_READ`.
- Negotiated application, PFC, and ETS data are parsed by `bnx2x_dcbx_get_ap_feature`, `bnx2x_dcbx_get_pfc_feature`, and `bnx2x_dcbx_get_ets_feature`. The application parser recognizes default Ethernet, iSCSI TCP port `0xCBC`, and FCoE ethertype `0x8906`, selecting the highest advertised priority.
- ETS/COS construction first maps priorities to priority groups, then collapses CEE priority groups to either two COS entries on E2/E3A0 or up to three supported COS entries on E3B0. Strict priority group 15 and pauseable/non-pauseable mixes receive special handling.
- Hardware programming is split: `bnx2x_pfc_set_pfc` programs NIG/MAC/BRB PFC state through link helpers; `bnx2x_dcbx_update_ets_params` disables ETS first, then applies either two-COS legacy configuration or E3B0 ETS parameters; `bnx2x_dcbx_fw_struct` fills `struct bnx2x_func_tx_start_params` for the TX start ramrod.

## Dependencies

- Linux networking and DCBNL APIs: `<linux/netdevice.h>`, `<linux/rtnetlink.h>`, and `<net/dcbnl.h>`.
- Driver-private headers: `bnx2x.h`, `bnx2x_cmn.h`, and `bnx2x_dcb.h`.
- Register and shared-memory access macros such as `REG_RD`, `REG_WR`, `SHMEM2_RD`, `SHMEM2_HAS`, `SHMEM_RD`, `BP_PORT`, `BP_PATH`, and chip predicates like `CHIP_IS_E3B0`.
- Link and hardware helper calls including `bnx2x_update_pfc`, `bnx2x_ets_disabled`, `bnx2x_ets_bw_limit`, `bnx2x_ets_strict`, `bnx2x_ets_e3b0_config`, `bnx2x_func_state_change`, `bnx2x_schedule_sp_rtnl`, `bnx2x_set_local_cmng`, and `bnx2x_fw_command`.
- DCBX bitfield macros and firmware constants from the hardware/software interface headers, including `DCBX_PG_BW_GET`, `DCBX_PRI_PG_GET`, `DCBX_APP_ENTRY_VALID`, `DCBX_REMOTE_MIB_ERROR`, and shared-memory DCBX offsets.

## Integration Points

- Management firmware integration happens through LLDP/DCBX shared memory MIBs and firmware messages. The driver writes admin MIBs, reads negotiated local/remote MIBs, and uses driver flags such as `DRV_FLAGS_DCB_CONFIGURED` and `DRV_FLAGS_DCB_MFW_CONFIGURED` to coordinate PMF migration and firmware-owned configuration.
- Netdevice integration happens by updating `bp->prio_to_cos` and scheduling `BNX2X_SP_RTNL_SETUP_TC`, `BNX2X_SP_RTNL_TX_STOP`, and later TX resume work through the slowpath.
- Link integration is through `bp->link_params` and `bp->link_vars`, especially PFC and ETS programming. PHY access is serialized with `bnx2x_acquire_phy_lock`.
- Multifunction integration appears in PMF checks, `bnx2x_link_sync_notify`, and `bnx2x_dcbx_pmf_update`, which reconstructs DCB state after PMF ownership changes.
- DCBNL integration, when compiled, lets userspace inspect and configure CEE DCB state, capabilities, PG/PFC/app settings, DCBX mode, feature flags, and peer TLVs.

## Risks

- Shared-memory MIB reads depend on matching sequence numbers; stale or unsupported offsets return errors and prevent DCB reconfiguration.
- COS reduction logic is complex and chip-specific. Incorrect handling of strict priority, bandwidth sums, or pauseable/non-pauseable masks can map traffic to the wrong hardware class or produce invalid ETS programming.
- The DCB state machine assumes TX is stopped before sensitive hardware reconfiguration. Skipping or reordering `TX_STOP`, PFC/ETS programming, and `TX_START` risks traffic corruption or inconsistent queue state.
- DCBNL setters modify admin configuration only when `bp->dcb_state` and `bp->dcbx_mode_uset` are valid; callers that expect immediate hardware changes before `setall` will be wrong.
- Some failure paths call `bnx2x_panic` after TX stop/resume ramrod failures, so incorrect ramrod sequencing is high impact.
- E1x devices are forced to DCB disabled; accidentally bypassing that guard would expose unsupported chip paths.

## Test/Build Signals

- Build coverage requires `bnx2x_dcb.c` to compile both with and without `BCM_DCBNL`; the exported `bnx2x_dcbnl_ops` exists only in the DCBNL configuration.
- Runtime negotiation signal: `BNX2X_DCBX_STATE_NEG_RECEIVED` should read MIBs successfully, update app TLVs, update `prio_to_cos`, and schedule traffic-class setup/TX stop.
- Hardware signal: after `BNX2X_DCBX_STATE_TX_PAUSED`, PFC and ETS settings should be reflected in link programming, local congestion management should be reinitialized, and TX resume should carry an incremented `dcb_version`.
- DCBNL signal: `dcbtool`/netlink queries should report CEE capabilities, peer app/PG/PFC state, and negotiated feature flags consistent with `bp->dcbx_local_feat` and `bp->dcbx_remote_feat`.
- Negative tests should cover unsupported shared-memory offsets, invalid app table size, E1x devices, recovery-state rejection in `setall`, and invalid feature/capability IDs.
