# Research: sources/linux/drivers/gpu/drm/radeon/kv_dpm.h

## Purpose

`kv_dpm.h` defines the private data model and SMC helper interface for Kaveri/Kabini/Mullins Radeon dynamic power management. It is the shared contract between `kv_dpm.c`, which owns DPM policy and state transitions, and `kv_smc.c`, which performs SMC message and SRAM access.

The header captures how graphics, UVD, VCE, ACP, SAMU, NB DPM, BAPM, CAC, DIDT, thermal throttling, and power-gating state are represented for these APUs.

## Important APIs/Data Structures

- `SMU__NUM_SCLK_DPM_STATE`, `SMU__NUM_MCLK_DPM_LEVELS`, `SMU__NUM_LCLK_DPM_LEVELS`, and `SMU__NUM_PCIE_DPM_LEVELS` define table dimensions expected by the SMU firmware structures.
- `KV_NUM_NBPSTATES` fixes the number of northbridge power states stored in system-info arrays.
- `enum kv_pt_config_reg_type` classifies config writes as normal MMIO, SMC indirect, DIDT indirect, cache-only staging, or sentinel maximum.
- `struct kv_pt_config_reg` describes one masked register-field write: offset, mask, shift, value, and register-space type.
- `struct kv_lcac_config_values` and `struct kv_lcac_config_reg` describe LCAC block/signal/threshold fields, though this subset does not show active users.
- `struct kv_pl` is one Kaveri power level with SCLK, voltage index, deep-sleep and slow-sleep divider indexes, NB/display/VCE watermark hints, and GNB-slow/NB-state controls.
- `struct kv_ps` wraps an array of `kv_pl` levels plus requested-state policy outputs such as `need_dfs_bypass` and NB DPM index bounds.
- `struct kv_sys_info` holds BIOS-derived boot clocks, dentist VCO, NB DPM clocks, boot voltage, HTC limits, SCLK/VID mapping tables, and UMA channel count.
- `struct kv_power_info` is the main driver-private DPM state. It stores thresholds, SMC table offsets, SMU table images, boot levels, intervals, feature caps, power-gating booleans, NB DPM state, and cached current/requested `radeon_ps` plus `kv_ps` copies.
- The declared SMC API includes `kv_notify_message_to_smu()`, `kv_dpm_get_enable_mask()`, `kv_send_msg_to_smc_with_parameter()`, `kv_read_smc_sram_dword()`, `kv_smc_dpm_enable()`, `kv_smc_bapm_enable()`, and `kv_copy_bytes_to_smc()`.

## Control Flow

This header has no executable logic, but it defines the data passed through the Kaveri DPM lifecycle:

1. `kv_dpm_init()` allocates and fills `struct kv_power_info`.
2. BIOS/system tables populate `kv_sys_info`, `kv_ps`, and dependency-table-derived SMU level arrays.
3. `kv_dpm_enable()` discovers SMU table offsets, uploads `SMU7_Fusion_DpmTable` fields from `kv_power_info`, and enables firmware features through the declared SMC functions.
4. Power-state transitions update `requested_rps`/`requested_ps`, recalculate valid graphics levels and NB policy fields, then upload modified SMU table bytes.
5. Media power-gating paths update boot levels and DPM masks for UVD/VCE/SAMU/ACP.
6. `kv_dpm_fini()` releases the private objects referenced by `rdev->pm.dpm.priv` and `ps_priv`.

## Dependencies

- `smu7_fusion.h` supplies SMU firmware table types such as `SMU7_Fusion_GraphicsLevel`, `SMU7_Fusion_ACPILevel`, `SMU7_Fusion_UvdLevel`, and `SMU7_Fusion_ExtClkLevel`.
- `trinity_dpm.h` supplies Sumo/Trinity DPM constants and mapping-table structures such as `SUMO_MAX_HARDWARE_POWERLEVELS`.
- `ppsmc.h` supplies SMC message types and constants used by the SMC helper prototypes.
- Radeon core headers must be present in the including C file to define `struct radeon_device`, `struct radeon_ps`, `u8`, `u16`, `u32`, and `bool`.

## Integration Points

- `kv_dpm.c` uses the private structs as the authoritative software mirror of the firmware DPM table and power policy.
- `kv_smc.c` implements the SMC helper prototypes and enforces SRAM alignment/bounds for table access.
- The broader Radeon DPM framework stores `struct kv_power_info` in `rdev->pm.dpm.priv` and stores per-power-state `struct kv_ps` objects in each `radeon_ps.ps_priv`.
- SMU firmware integration is explicit through the `SMU7_Fusion_*` arrays and offsets stored in `dpm_table_start`, `soft_regs_start`, and `sram_end`.
- BIOS/ATOM integration enters through `kv_sys_info` and the SCLK/VID mapping tables that are filled from integrated system and power-play tables.

## Risks

- Many fields mirror firmware structure layout. Size, endian, or offset mismatches will corrupt SMU SRAM uploads.
- `struct kv_power_info` mixes feature caps, current state, requested state, boot state, firmware offsets, and table images. Partial initialization is risky because later code assumes most fields are valid.
- `ps_priv` stores `struct kv_ps`; callers must keep `radeon_ps` and `kv_ps` lifetimes aligned.
- Raw count fields such as `graphics_dpm_level_count`, media level counts, and table dimensions must stay within the corresponding fixed arrays.
- The comment on `SMU__NUM_PCIE_DPM_LEVELS` marks uncertainty, so any PCIE DPM extension should revisit this constant.

## Test/Build Signals

- Compile signal: both `kv_dpm.c` and `kv_smc.c` should compile with this header and resolve SMU firmware table types from the included headers.
- Link signal: every SMC helper declared here should be implemented by `kv_smc.c`.
- Runtime signal: successful DPM init/enable implies `kv_power_info` was populated, SMC offsets were read, SMU table bytes uploaded, and SMC messages accepted.
- Regression signal: failures in media power gating, BAPM toggling, thermal throttling, or current-clock reporting often indicate bad state in one of the structs defined here.
