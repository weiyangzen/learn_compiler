# Research: sources/linux/drivers/gpu/drm/amd/pm/swsmu/smu13/smu_v13_0_4_ppt.c

## Purpose
This file implements the SMU13.0.4 PPT backend for APU-oriented parts. It provides chip-specific message, feature, and table mappings; initializes compact SMU table state; implements APU metrics v2.1, sensors, watermarks, DPM clock display/forcing, performance-level clock limits, S4/S0ix unload handling, Mode2 reset, and finally installs the callbacks through `smu_v13_0_4_set_ppt_funcs()`.

## Important APIs/Data Structures
- Mapping tables: `smu_v13_0_4_message_map`, `smu_v13_0_4_feature_mask_map`, and `smu_v13_0_4_table_map`.
- Table lifecycle: `smu_v13_0_4_init_smc_tables` allocates `DpmClocks_t`, `SmuMetrics_t`, `Watermarks_t`, and a `gpu_metrics_v2_1` driver table; `smu_v13_0_4_fini_smc_tables` frees them.
- Metrics/sensors: `smu_v13_0_4_get_gpu_metrics`, `smu_v13_0_4_get_smu_metrics_data`, `smu_v13_0_4_read_sensor`, and `smu_v13_0_4_get_current_clk_freq`.
- Clock/DPM control: `smu_v13_0_4_get_dpm_freq_by_index`, `smu_v13_0_4_get_dpm_level_count`, `smu_v13_0_4_emit_clk_levels`, `smu_v13_0_4_get_dpm_ultimate_freq`, `smu_v13_0_4_set_soft_freq_limited_range`, `smu_v13_0_4_force_clk_levels`, `smu_v13_0_4_set_performance_level`, and `smu_v13_0_4_set_fine_grain_gfx_freq_parameters`.
- Display/memory interface: `smu_v13_0_4_set_watermarks_table` converts DC watermark ranges to `Watermarks_t` and writes the table once.
- Registration: `smu_v13_0_4_ppt_funcs`, `smu_v13_0_4_init_msg_ctl`, and `smu_v13_0_4_set_ppt_funcs`.

## Control Flow
Registration sets the PPT function table, feature/table maps, driver interface version, marks the context as APU, and initializes mailbox control. IP 13.0.4 uses this file's base-index-1 mailbox registers, while sibling IPs use the shared `smu_v13_0_init_msg_ctl` with the 13.0.4 message map.

Initialization declares only WATERMARKS, DPMCLOCKS, and SMU_METRICS firmware tables, then allocates CPU-side clocks, metrics, watermarks, and GPU metrics cache storage. Default DPM table population is delegated to the shared `smu_v13_0_set_default_dpm_tables`, which pulls `SMU_TABLE_DPMCLOCKS` into the clocks table.

Feature shutdown sends `PrepareMp1ForUnload` when disabling features outside S0ix. On S4 it first sends a GFX device driver reset in Mode2 as a workaround for invalid GC/RLC/PMFW state. Metrics reads refresh or copy `SmuMetrics_t`, translate values to generic sensors, and build `gpu_metrics_v2_1` including GFX/SOC/core/L3 temperatures, activities, power, core clocks, and throttler status.

Clock reporting uses firmware-reported DPM clock tables for SOC, VCN, memory/FCLK and a three-level synthetic GFX view based on actual/default hard-min and soft-max values. Forcing clocks selects min/max DPM indices from a bitmask and sends clock-domain-specific hard-min/soft-max SMC messages. Performance levels compute target limits for high, low, auto, and UMD profiles, then program SCLK, FCLK, SOCCLK, VCLK, and DCLK as applicable.

## Dependencies
- SMU13.0.4 PMFW/interface headers: `smu13_driver_if_v13_0_4.h`, `smu_v13_0_4_ppsmc.h`, and `smu_v13_0_4_pmfw.h`.
- Shared SMU13 helpers from `smu_v13_0.c` for firmware status, VBIOS boot values, VCN/JPEG power, GFXOFF, default DPM table update, OD edit, IMU GFX power-up, and mailbox initialization for sibling IPs.
- SMU common helpers for metrics table refresh, feature masks, PP feature masks, watermarks writing, and SMC message sends.
- AMDGPU state flags such as `in_s0ix`, `in_s4`, APU context state, and PM table infrastructure.

## Integration Points
- The `pptable_funcs` table is consumed by common SMU lifecycle and sysfs/hwmon code.
- DC/display integrates through `set_watermarks_table` and DCF/SOC watermark rows.
- Media power integrates through shared VCN/JPEG callbacks and VCN clock-limit messages.
- Overdrive integration is narrow and reuses shared `smu_v13_0_od_edit_dpm_table` for GFX min/max.
- Reset integration uses a 13.0.4-specific Mode2 GFX device driver reset message.

## Risks
- Unit conversions in metrics are inconsistent by field: some metrics are divided by 100, power is shifted and divided by 1000, temperatures are divided by 100 before centigrade scaling.
- GFX sysfs levels include a synthetic middle value of 1100 MHz when current frequency is not min/max, so it is not a full firmware DPM table.
- VCLK soft limits require `SMU_13_VCLK_SHIFT`; using the same encoding for other clock types would be wrong.
- `force_clk_levels` rejects GFX and MCLK directly; callers must use OD/performance paths for GFX and understand memory/FCLK table ordering.
- Watermarks are written only once after `WATERMARKS_LOADED`; later range changes may be ignored unless bitmap state is reset by surrounding code.
- Wrong IP dispatch can select incorrect mailbox base indices.

## Test/Build Signals
- Build signal: generated 13.0.4 PMFW structures and PPSMC message IDs must match mapping/table code.
- Initialization signal: DPMCLOCKS, SMU_METRICS, WATERMARKS, and GPU metrics driver table allocate successfully and are freed cleanly.
- Runtime signals: APU GPU metrics v2.1, sensor reads, clock level sysfs output, watermarks upload, VCN/JPEG power control, GFXOFF, IMU power-up, and Mode2 reset work on supported hardware.
- Suspend/resume signal: S4 shutdown path should send Mode2 reset before MP1 unload, while S0ix should avoid the unload path.
- Negative signals: invalid DPM level index, missing clock table, failed SMC hard-min/soft-max messages, or wrong mailbox responses indicate firmware/table or dispatch mismatch.
