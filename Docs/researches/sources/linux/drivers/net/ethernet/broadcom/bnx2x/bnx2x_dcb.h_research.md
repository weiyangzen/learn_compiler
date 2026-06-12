# Research: sources/linux/drivers/net/ethernet/broadcom/bnx2x/bnx2x_dcb.h

## Purpose

This header defines the private DCB/DCBX contract used by the `bnx2x` driver. It declares the runtime and administrative data structures that `bnx2x_dcb.c` fills, the helper structures used while converting negotiated CEE priority-group data into hardware COS assignments, and the DCB entry points consumed by the rest of the driver.

## Important APIs/Data Structures

- `struct bnx2x_dcbx_app_params` stores whether application priority data is enabled and the selected priorities for network, iSCSI, and FCoE traffic.
- `struct bnx2x_dcbx_cos_params` describes a hardware class of service: bandwidth table value, priority bitmask, strict priority rank, and pauseability.
- `struct bnx2x_dcbx_pg_params` groups ETS state, including enablement, valid COS count, and up to `DCBX_COS_MAX_NUM` COS entries. This driver caps supported COSes at `BNX2X_MAX_COS_SUPPORT`, currently 3.
- `struct bnx2x_dcbx_pfc_params` tracks PFC enablement and the priority mask considered non-pauseable.
- `struct bnx2x_dcbx_port_params` aggregates PFC, ETS, and application parameters as the active DCB port state.
- `struct bnx2x_config_lldp_params` and `struct bnx2x_config_dcbx_params` represent driver/admin LLDP and DCBX settings used to update the firmware admin MIB.
- `struct bnx2x_admin_priority_app_table` stores up to `DCBX_CONFIG_MAX_APP_PROTOCOL` admin app-priority entries with traffic type, app ID, and priority.
- `struct cos_entry_help_data`, `struct cos_help_data`, `struct pg_entry_help_data`, and `struct pg_help_data` are conversion scratch structures used while joining priority groups and assigning COS entries.
- Public declarations include `bnx2x_dcbx_update`, `bnx2x_dcbx_init_params`, `bnx2x_dcbx_set_state`, `bnx2x_dcbx_set_params`, `bnx2x_dcbx_pmf_update`, `bnx2x_dcbx_stop_hw_tx`, and `bnx2x_dcbx_resume_hw_tx`. Under `BCM_DCBNL`, it also declares `bnx2x_dcbnl_ops` and `bnx2x_dcbnl_update_applist`.

## Control Flow

- The header does not execute logic, but it defines the states consumed by `bnx2x_dcbx_set_params`: negotiation received, TX paused, and TX released.
- Admin configuration structures are initialized by `bnx2x_dcbx_init_params`, optionally altered by DCBNL setters, written to the firmware admin MIB by `bnx2x_dcbx_init`, and later reflected in negotiated local/remote MIB reads.
- Runtime structures are populated when firmware negotiation is read: application priorities feed priority-group analysis, PFC masks split pauseable from non-pauseable priorities, and ETS/COS parameters feed TX-start and link-ETS programming.
- The flag macros `GET_FLAGS`, `SET_FLAGS`, and `RESET_FLAGS` support bitfield manipulation throughout DCB MIB/admin handling.

## Dependencies

- The header includes `bnx2x_hsi.h`, which supplies firmware-facing constants and structures such as DCBX COS limits, priority group sizes, traffic types, and LLDP/DCBX bitfields.
- It forward-declares `struct bnx2x` and `struct work_struct` users depend on kernel and driver declarations available at include sites.
- Constants such as `ETH_TYPE_FCOE`, `TCP_PORT_ISCSI`, `MAX_PFC_PRIORITIES`, `DCBX_STRICT_PRIORITY`, and `DCBX_E2E3_MAX_NUM_COS` are used by the implementation to interpret CEE application TLVs and hardware constraints.
- The `BCM_DCBNL` conditional depends on kernel DCB netlink support and exposes DCBNL-specific symbols only when that feature is compiled.

## Integration Points

- `bnx2x.h` likely embeds `struct bnx2x_dcbx_port_params` and `struct bnx2x_config_dcbx_params` in the main device object; this header defines their layout for all driver modules that need DCB state.
- `bnx2x_dcb.c` is the primary implementation consumer, but other driver paths can call the declared DCB lifecycle functions during load, link events, PMF migration, slowpath work, and TX stop/resume.
- DCBNL integration is surfaced by `bnx2x_dcbnl_ops`, which can be attached to the netdevice by core driver setup when enabled.
- Hardware integration is indirect: COS/PFC fields are converted into link-layer PFC/ETS programming and firmware TX-start parameters.

## Risks

- `BNX2X_MAX_COS_SUPPORT` is lower than some hardware/firmware maximums, so any future expansion must update data structure sizing, conversion logic, and DCBNL-reported capabilities together.
- Mask macros cast and invert priority bits; misuse outside the intended 8-priority domain can accidentally include high bits.
- `BNX2X_DCBX_STRICT_INVALID` is defined as `DCBX_COS_MAX_NUM`, so code must treat strict priority as valid only below that sentinel.
- Admin app table capacity is four entries. DCBNL setters must reject overflow, and reports/configuration tools must not assume arbitrary application table size.
- `BNX2X_IS_ETS_ENABLED(bp)` depends on both global DCB state and negotiated ETS enablement; using only one field can produce incorrect behavior.

## Test/Build Signals

- Build signal: the header must compile in translation units with and without `BCM_DCBNL`; missing DCBNL types should not leak into non-DCBNL builds.
- ABI signal inside the driver: changing these structures requires recompiling all `bnx2x` objects that access embedded DCB state in `struct bnx2x`.
- Functional signal: negotiated FCoE, iSCSI, and default network app priorities should map through `traffic_type_priority` and produce valid COS/PFC masks.
- Boundary signal: tests should exercise invalid priorities, strict priority group 15, three-COS E3B0 paths, two-COS legacy paths, and full admin app table behavior.
