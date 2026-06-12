# Research: sources/linux/drivers/ras/amd/atl/system.c

## Purpose
`system.c` detects system-wide AMD Data Fabric configuration for ATL. It determines the DF revision, reads fabric ID masks/shifts, detects MI300 and Zen4 server quirks, records DRAM hole base and coherent-station map count, and exposes helpers for deriving an ATL node ID from socket/die IDs.

## Important APIs/Data Structures
- `const guid_t norm_to_sys_guid` identifies the AMD PRM normalized-to-system address handler.
- Public APIs: `int determine_node_id(struct addr_ctx *ctx, u8 socket_id, u8 die_id)` and `int get_df_system_info(void)`.
- Global mutable state: `df_cfg`, including revision, masks, shifts, map counts, DRAM hole base, and flags such as `heterogeneous`, `prm_only`, and `socket_id_shift_quirk`.
- Generation helpers decode mask registers: `df2_get_masks_shifts()`, `df3_get_masks_shifts()`, `df3p5_get_masks_shifts()`, and `df4_get_masks_shifts()`.

## Control Flow
`get_df_system_info()` calls `determine_df_rev()`. DF4+ is detected from D18F0x40 major/minor revision fields; pre-DF4 falls back to probing mask registers that read as zero on older generations. DF4 handling reads device/vendor IDs to apply the Zen4 socket shift quirk or detect MI300, in which case `get_umc_info_mi300()` is required. Unknown newer DF revisions require an ACPI PRM handler and set `prm_only`.

After revision detection, non-PRM-only systems apply node-ID shift normalization, set the number of coherent-station maps, read the DRAM hole base, and dump `df_cfg`. `determine_node_id()` later combines socket and die inputs using the populated masks/shifts and rejects nonzero inputs when the corresponding mask is absent.

## Dependencies
This file depends on DF indirect register accessors, field masks from `reg_fields.h`, ACPI PRMT availability checks, topology constants from ATL internals, and MI300 UMC setup from `umc.c`.

## Integration Points
All ATL translation code depends on `df_cfg` populated here. `map.c` uses revision, map count, and masks; `umc.c` uses heterogeneity and PRM-only flags; `prm.c` uses the GUID defined here. `determine_node_id()` feeds address contexts before map reads.

## Risks
Revision detection is hardware-specific and relies on read-as-zero behavior for legacy registers. Incorrect quirk detection can shift node/socket masks incorrectly. For future DF revisions, translation becomes PRM-only; if firmware lacks the handler, initialization returns `-ENODEV`.

## Test/Build Signals
Build requires ATL internal declarations and ACPI PRMT headers. Runtime signals include warnings when DF revision or DRAM hole base cannot be read, `pr_debug()` dumps of `df_cfg`, and successful MI300 initialization via `get_umc_info_mi300()`.
