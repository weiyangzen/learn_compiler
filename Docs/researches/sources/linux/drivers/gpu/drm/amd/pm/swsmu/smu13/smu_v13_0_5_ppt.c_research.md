# Research: sources/linux/drivers/gpu/drm/amd/pm/swsmu/smu13/smu_v13_0_5_ppt.c

## Purpose

This file implements the SMU powerplay table function set for AMD SMU 13.0.5 APU parts. It adapts the generic `amdgpu_smu` / SWSMU framework to the 13.0.5 firmware interface by defining firmware message mappings, feature and table mappings, SMU table allocation, metrics conversion, sensor reads, watermark uploads, clock reporting, overdrive edits, DPM forcing, and reset/unload behavior.

The public entry point is `smu_v13_0_5_set_ppt_funcs()`, which installs `smu_v13_0_5_ppt_funcs` into `struct smu_context`, marks the target as an APU, assigns the driver interface version, and initializes message-control registers for MP1 mailboxes.

## Important APIs and Data Structures

- `smu_v13_0_5_ppt_funcs`: the `struct pptable_funcs` vtable consumed by the common SMU layer. It wires 13.0.5-specific handlers for table init/fini, DPM controls, sensors, metrics, clock-level sysfs, overdrive edits, performance level selection, mode2 reset, and fine-grain GFX clock defaults.
- `smu_v13_0_5_message_map`: maps common `SMU_MSG_*` names to 13.0.5 `PPSMC_MSG_*` firmware commands, including VCN/JPEG power gating, DPM clock limits, metric/table transfers, GFX reset, and MP1 unload.
- `smu_v13_0_5_feature_mask_map`: maps common SMU feature bits to firmware feature bits for PPT, TDC, thermal, CCLK/FCLK/LCLK/GFX/SOCCLK/VCN DPM, GFXOFF, and related low-power features.
- `smu_v13_0_5_table_map`: declares valid firmware tables for watermarks, SMU metrics, custom DPM, and DPM clocks.
- `smu_v13_0_5_dpm_features`: a `struct smu_feature_bits` mask used by `smu_v13_0_5_is_dpm_running()` to require the expected DPM-related feature set.
- Firmware-interface tables from included headers: `Watermarks_t`, `DpmClocks_t`, and `SmuMetrics_t`.
- Driver-owned SMU table pointers in `smu->smu_table`: `clocks_table`, `metrics_table`, `watermarks_table`, and the cached driver GPU metrics table initialized with `SMU_DRIVER_TABLE_GPU_METRICS`.
- GFX overdrive state in `struct smu_context`: `gfx_default_hard_min_freq`, `gfx_default_soft_max_freq`, `gfx_actual_hard_min_freq`, and `gfx_actual_soft_max_freq`.

## Control Flow

Initialization starts with `smu_v13_0_5_set_ppt_funcs()`. The function stores the vtable and mapping arrays on `smu`, sets `smu->is_apu = true`, sets `SMU13_0_5_DRIVER_IF_VERSION`, and calls `smu_v13_0_5_init_msg_ctl()`. Message control binds MP1 C2P message, response, and argument registers to `smu_msg_v1_ops`.

SMU table setup flows through `smu_v13_0_5_init_smc_tables()`. It declares firmware tables with `SMU_TABLE_INIT()`, allocates zeroed host-side clock, metrics, and watermark buffers, then initializes the driver GPU metrics cache as `struct gpu_metrics_v2_1`. The error path releases any earlier allocations before returning `-ENOMEM`. Shutdown uses `smu_v13_0_5_fini_smc_tables()` to free the same buffers and finish the driver metrics table.

Metrics and sensors are layered. `smu_v13_0_5_get_smu_metrics_data()` refreshes `SmuMetrics_t` through `smu_cmn_get_metrics_table()` and translates requested `MetricsMember_t` values to caller units. `smu_v13_0_5_read_sensor()` maps AMDGPU sensor IDs to those metrics and reports a 4-byte result for supported sensors. `smu_v13_0_5_get_gpu_metrics()` bypasses the cache, fills `struct gpu_metrics_v2_1`, sets boottime as `system_clock_counter`, and updates the driver metrics cache timestamp.

Watermarks are staged in `smu_v13_0_5_set_watermarks_table()`. Reader ranges populate `WM_DCFCLK` rows, writer ranges populate `WM_SOCCLK` rows, and the table is uploaded only once after `WATERMARKS_EXIST` is set and before `WATERMARKS_LOADED` is set.

Clock management uses DPM clock tables plus firmware messages. `smu_v13_0_5_set_default_dpm_tables()` downloads `SMU_TABLE_DPMCLOCKS`. DPM level count and frequency helpers read `DpmClocks_t`. `smu_v13_0_5_get_dpm_ultimate_freq()` returns min/max from the DPM table when the relevant feature is enabled, or falls back to boot frequency when DPM is disabled. `smu_v13_0_5_emit_clk_levels()` formats OD and DPM clock levels for sysfs. `smu_v13_0_5_force_clk_levels()` only supports VCLK/DCLK masks and uploads matching soft min/max VCN limits.

Performance-level changes are implemented by `smu_v13_0_5_set_performance_level()`. HIGH, LOW, AUTO, and selected profile modes compute target min/max for SCLK, VCLK, and DCLK, then apply them via `smu_v13_0_5_set_soft_freq_limited_range()`. Manual and profile-exit are no-ops. `profile_min_mclk` is explicitly unsupported.

Overdrive editing is handled by `smu_v13_0_5_od_edit_dpm_table()`. It requires manual DPM mode, validates input count and bounds, stages actual hard-min or soft-max GFX frequency, restores defaults, or commits by sending `SetHardMinGfxClk` and `SetSoftMaxGfxClk`.

Reset and unload flow is small. `smu_v13_0_5_system_features_control()` sends `PrepareMp1ForUnload` only on disable and only outside S0ix. `smu_v13_0_5_mode2_reset()` sends `GfxDeviceDriverReset` with `SMU_RESET_MODE_2`.

## Dependencies

- Generic AMDGPU and SMU context types from `amdgpu.h`, `amdgpu_smu.h`, `smu_v13_0.h`, and `smu_cmn.h`.
- SMU 13.0.5 firmware interface definitions from `smu13_driver_if_v13_0_5.h`, `smu_v13_0_5_ppsmc.h`, and `smu_v13_0_5_pmfw.h`.
- Common helper APIs such as `smu_cmn_send_smc_msg*()`, `smu_cmn_get_metrics_table()`, `smu_cmn_update_table()`, `smu_cmn_write_watermarks_table()`, `smu_driver_table_init()`, `smu_driver_table_ptr()`, and `smu_driver_table_update_cache_time()`.
- Shared SMU 13.0 helpers for VBIOS boot values, driver table location, GFXOFF control, boot frequency fallback, firmware status/version checks, and feature-mask queries.
- Kernel memory, mutex, time, sysfs emit, and device logging facilities.

## Integration Points

- The common power-management layer calls through `smu->ppt_funcs`; this file supplies the 13.0.5 implementation for the common SMU lifecycle and user-facing power-management operations.
- Firmware interaction is mediated by `smu_v13_0_5_message_map` and the MP1 mailbox registers configured in `smu_v13_0_5_init_msg_ctl()`.
- Sysfs clock and overdrive interfaces are backed by `emit_clk_levels`, `force_clk_levels`, `od_edit_dpm_table`, and `set_performance_level`.
- Sensor and metrics consumers call `read_sensor` and `get_gpu_metrics`, which translate firmware `SmuMetrics_t` fields into AMDGPU sensor values and the generic GPU metrics table.
- Display watermarks are accepted through `set_watermarks_table` and uploaded to the SMU using the common watermark writer.
- Media power management hooks `dpm_set_vcn_enable` and `dpm_set_jpeg_enable` issue direct VCN/JPEG power-up and power-down SMC messages.

## Risks

- Unit conversions are manual. Temperature, power, activity, and clock paths use different scaling conventions, so changing firmware field units or common sensor expectations can silently misreport values.
- DPM table ordering is asymmetric for memory/fabric clocks: max/min selection for `MCLK`, `UCLK`, and `FCLK` uses reversed DF p-state indices. A firmware table layout change could invert reported limits.
- `smu_v13_0_5_get_smu_metrics_data()` returns `UINT_MAX` for unsupported members but still returns success; callers must treat that sentinel carefully.
- Watermarks upload only once after `WATERMARKS_LOADED` is set. Later range changes in the same session would update the cached table but not be re-uploaded through this function.
- GFX overdrive commit does not send either frequency if the staged minimum exceeds the staged maximum, but staged invalid values can persist until restore/default handling.
- `smu_v13_0_5_force_clk_levels()` supports VCLK/DCLK only; callers forcing other clocks get `-EINVAL`, even though `emit_clk_levels` displays several clock types.
- Firmware mailbox register constants are hard-coded locally, so register definition drift would break message transport for this ASIC path.

## Test/Build Signals

- Compile coverage requires the included SMU 13.0.5 firmware-interface headers to provide all `PPSMC_MSG_*`, `FEATURE_*`, `Watermarks_t`, `DpmClocks_t`, `SmuMetrics_t`, and driver interface version symbols.
- Basic runtime bring-up signals are successful `init_smc_tables`, `check_fw_status`, `check_fw_version`, `set_driver_table_location`, and `set_default_dpm_table`.
- DPM health can be checked through `is_dpm_running`, clock-level sysfs output, and successful HIGH/LOW/AUTO performance level transitions.
- Sensor validation should cover GPU load, VCN load, input power, edge/hotspot temperatures, GFX MCLK/SCLK, VDDGFX, and VDDSOC.
- Media power-gating tests should exercise VCN/JPEG enable and disable paths and confirm the firmware accepts the corresponding SMC messages.
- Reset testing should include mode2 reset and unload paths, with special attention to the `adev->in_s0ix` guard.
