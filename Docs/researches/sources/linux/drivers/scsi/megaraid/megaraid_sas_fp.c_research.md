# Research: sources/linux/drivers/scsi/megaraid/megaraid_sas_fp.c

## Purpose

`megaraid_sas_fp.c` implements the MegaRAID Fusion fast-path RAID mapping logic. It converts firmware RAID maps into a driver-local representation, validates map shape, computes physical disk/span/arm/LBA placement for logical-drive I/O, and maintains RAID-1 read load-balancing state. The output of this file is consumed by the Fusion I/O builder in `megaraid_sas_fusion.c` when deciding whether a SCSI command can be issued directly to a physical device through fast path or must be sent as logical-drive firmware I/O.

## Important APIs And Data Structures

- `MR_PopulateDrvRaidMap()` copies one of three firmware map formats into `struct MR_DRV_RAID_MAP_ALL`: dynamic descriptor-table maps, extended maps for up to 256 VDs, and legacy maps.
- `MR_ValidateMapInfo()` is the main validation/synchronization API. It populates the driver map, checks expected map size, updates uneven-span lookup state, updates RAID-1 load-balance flags, converts LD capability endianness, and refreshes `instance->ld_ids_from_raidmap`.
- `MR_BuildRaidContext()` is the core fast-path API used by the Fusion command builder. Given `struct IO_REQUEST_INFO`, a RAID context, and a driver RAID map, it computes region locks, fast-path eligibility, target physical device handle, physical block, span/arm encoding, RAID-5/6 division-offload metadata, and LUN pointer.
- `get_updated_dev_handle()` performs RAID-1 read balancing. It selects the better mirror arm based on pending command counts and last accessed block, updates `io_info->pd_interface`, increments the chosen PD pending counter, and returns the selected device handle.
- Accessor helpers such as `MR_LdRaidGet()`, `MR_ArPdGet()`, `MR_GetLDTgtId()`, `MR_TargetIdToLdGet()`, `MR_PdDevHandleGet()`, and `MR_LdSpanArrayGet()` centralize map indexing and endian conversion.
- `LD_SPAN_INFO` / `LD_SPAN_SET` cache derived uneven-span geometry for faster row/strip/span translation.
- `struct IO_REQUEST_INFO` is the per-I/O scratch object shared with `megaraid_sas_fusion.c`; it carries logical start/count, target id, read/write direction, PD handle/interface, physical block, fast-path status, span/arm, RAID-1 alternate handle, and read-ahead/data-arm metadata.

## Control Flow

Map refresh starts in `MR_ValidateMapInfo()`. It calls `MR_PopulateDrvRaidMap()` to normalize firmware map memory into `fusion->ld_drv_map[map_id & 1]`, rejects unexpected total size, then optionally precomputes uneven-span tables with `mr_update_span_set()` and RAID-1 load-balance flags with `mr_update_load_balance_params()`. It finally iterates target ids, maps them to LD indexes, converts LD capability bits from little endian, and records visible LD target ids.

Fast-path I/O translation starts in `MR_BuildRaidContext()`. It maps OS target id to LD, loads RAID geometry, calculates start/end strips and rows, and handles the special uneven-span path when `raid->rowDataSize` is zero but span row data is available. It computes a region lock range, checks `fpCapable`, read/write capability, and across-stripe capability, then fills common RAID context fields such as timeout, region lock type, VD target id, lock start/length, config sequence, and LUN pointer.

If Aero RAID-5/6 division offload is enabled for writes, `MR_BuildRaidContext()` calls `mr_get_phy_params_r56_rmw()` and returns after populating parity/log-arm metadata. Otherwise, if fast path is possible, it calls either `MR_GetPhyParams()` for regular maps or `mr_spanset_get_phy_params()` for uneven spans. Those helpers compute row/span/arm, map the span arm to an array member, fetch the PD device handle/interface, handle degraded RAID-1 alternate-arm fallback, and fill `span_arm`. For non-fast-path reads, it still probes each strip to validate lock behavior and degraded PD handling while leaving the command as LD I/O.

Uneven-span support is built around row/strip conversion helpers: `mr_spanset_get_span_block()`, `get_row_from_strip()`, `get_strip_from_row()`, and `get_arm_from_strip()`. They use precomputed `LD_SPAN_SET` entries, firmware quad elements, and span row widths to translate between logical strip coordinates and span-local coordinates.

RAID-1 load balancing is updated by `mr_update_load_balance_params()` during map validation and used by `get_updated_dev_handle()` at command build time. `megasas_get_best_arm_pd()` chooses between mirror arms using pending command counts and seek-distance approximation from `last_accessed_block`.

## Dependencies

This file depends on Linux kernel infrastructure for modules, PCI, SCSI, block I/O, atomics, logging, and 64-bit division via `do_div()`. It includes `megaraid_sas_fusion.h` for Fusion wire formats and driver RAID map structures, and `megaraid_sas.h` for adapter types, `struct megasas_instance`, constants such as `VENTURA_SERIES`, `INVADER_SERIES`, and SCSI/MegaRAID shared state.

The code assumes firmware-provided RAID map memory has already been DMA-filled into `fusion->ld_map[]`, and that driver-side buffers such as `fusion->ld_drv_map[]`, `fusion->log_to_span`, and `fusion->load_balance_info` were allocated by the Fusion initialization code.

## Integration Points

- `megasas_get_map_info()` in `megaraid_sas_fusion.c` calls `MR_ValidateMapInfo()` and enables `fusion->fast_path_io` only when validation succeeds.
- `megasas_sync_map_info()` uses `MR_LdRaidGet()` and `MR_GetLDTgtId()` to build the pending LD map synchronization payload.
- `megasas_build_ldio_fusion()` calls `MR_TargetIdToLdGet()`, `MR_LdRaidGet()`, `MR_BuildRaidContext()`, and `get_updated_dev_handle()` to build either FP or LD I/O frames.
- `megasas_build_ld_nonrw_fusion()` and `megasas_build_syspd_fusion()` use map accessors to resolve single-disk fast-path handles.
- Completion in `complete_cmd_fusion()` decrements the load-balance pending count for commands marked with `MEGASAS_LOAD_BALANCE_FLAG`; this balances the increment done in `get_updated_dev_handle()`.

## Risks

- Dynamic map descriptor parsing copies firmware-described element counts into fixed driver arrays with limited local validation. A bad descriptor type/offset/element count could create out-of-bounds reads or writes if firmware data is corrupt.
- Many span calculations depend on nonzero geometry fields. Some paths explicitly reject zero divisors, but helpers such as `mega_mod64()` and `mega_div64_32()` only log on zero divisor before calling `do_div()`, so caller validation is critical.
- `MR_ValidateMapInfo()` converts `raid->capability` in-place to CPU endianness. Revalidating or sharing the same map with code expecting little-endian capability bits would be hazardous.
- RAID-1 load balancing updates `last_accessed_block` without a local lock. Pending counts are atomic, but locality state can race across CPUs and should be treated as heuristic only.
- Uneven-span paths return sentinel `-1ULL` / `-1U` through unsigned types. Callers usually compare against those sentinels, but new callers must preserve that convention.
- `lb_pending_cmds` is a writable module parameter only at load time; invalid values are clamped lazily in `mr_update_load_balance_params()`.

## Test And Build Signals

- Compile coverage must include this file together with `megaraid_sas_fusion.c` and `megaraid_sas.h`, because several functions are cross-file APIs rather than static helpers.
- Useful build warnings would include endian-conversion mismatches, array bounds in map copies, and format-width issues in debug logging.
- Runtime signals for this file include successful `megasas_get_map_info()` enabling `fusion->fast_path_io`, absence of "map info structure size" errors, no invalid span/strip debug messages, and successful fast-path I/O completion.
- Exercisable scenarios include legacy, extended, and dynamic RAID maps; RAID 0/1/5/6; single-span and uneven-span VDs; degraded RAID-1 reads; RAID-1 FP writes with alternate handle; and map updates that change LD sequence numbers.
