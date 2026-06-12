# Research: sources/linux/drivers/gpu/drm/amd/pm/swsmu/smu15/smu_v15_0_0_ppt.c

## Purpose

This file implements the SMU 15.0.0 PPT callbacks for an APU-oriented SMU15 platform. It maps common SMU messages, feature bits, and tables to SMU 15.0.0 firmware IDs, initializes watermarks/DPM clock/metrics tables, provides metrics and sensor reporting, controls watermarks, handles mode2 reset, reports and limits clocks, manages performance levels, powers VPE and UMSCH multimedia blocks, and registers the implementation through `smu_v15_0_0_set_ppt_funcs()`.

## Important APIs and Data Structures

The registration API is `smu_v15_0_0_set_ppt_funcs(struct smu_context *smu)`. It installs `smu_v15_0_0_ppt_funcs`, assigns feature and table maps, marks `smu->is_apu = true`, sets `SMU15_DRIVER_IF_VERSION_SMU_V15_0`, and initializes message control on C2PMSG registers 30 through 34.

Important callbacks in `smu_v15_0_0_ppt_funcs` include `init_smc_tables`, `fini_smc_tables`, `system_features_control`, `dpm_set_vcn_enable`, `dpm_set_jpeg_enable`, `set_default_dpm_table`, `read_sensor`, `is_dpm_running`, `set_watermarks_table`, `get_gpu_metrics`, `get_enabled_mask`, `gfx_off_control`, `mode2_reset`, `get_dpm_ultimate_freq`, `od_edit_dpm_table`, `emit_clk_levels`, `force_clk_levels`, `set_performance_level`, `set_fine_grain_gfx_freq_parameters`, `set_gfx_power_up_by_imu`, `dpm_set_vpe_enable`, `dpm_set_umsch_mm_enable`, and `get_dpm_clock_table`.

Key firmware-facing structures are `SmuMetrics_t`, `DpmClocks_t`, and `Watermarks_t`. Driver-facing structures include `struct gpu_metrics_v3_0`, `struct smu_msg_args`, `struct smu_feature_bits`, `struct pp_smu_wm_range_sets`, `struct smu_umd_pstate_table`, and `struct dpm_clocks`.

## Control Flow

SMU table initialization declares SMU tables for watermarks, DPM clocks, and metrics, allocates CPU-side caches for all three, initializes the GPU metrics driver table as version 3.0, and cleans up in reverse order on failure. Finalization frees the same caches and destroys the GPU metrics driver table.

Message/table transfers use `smu_v15_0_0_update_table()`, which copies data into the driver table for driver-to-SMU transfers, flushes HDP, sends either `TransferTableDram2Smu` or `TransferTableSmu2Dram` with table ID and GPU address, then invalidates HDP and copies data out for SMU-to-driver transfers. `set_default_dpm_tables` reads the `DPMCLOCKS` table into `smu_table->clocks_table`.

Metrics reads are cached for one millisecond. `smu_v15_0_0_get_smu_metrics_data()` maps metrics members to firmware fields and performs unit transformations for activity, power, temperature, SmartShift shares, and throttler residency. `read_sensor` exposes selected load, clock, temperature, power, voltage, and SmartShift sensors. `get_gpu_metrics` fills `gpu_metrics_v3_0` with temperatures, activities, residency, power, clocks, per-core data, and a boot-time timestamp.

DPM and clock reporting read from `DpmClocks_t`. Helpers compute per-index frequencies, level counts, DPM enable state, ultimate min/max frequencies, and current frequencies. `emit_clk_levels` prints OD SCLK/range data, discrete clock levels, or a three-level GFX view. `force_clk_levels` converts a bitmask to min/max DPM indexes and sends soft min/max messages for SOC, FCLK, VCLK, and DCLK.

Performance-level control computes target min/max clocks for high, low, auto, and profile modes, then applies soft ranges across GFX, FCLK, SOC, VCLK, VCLK1, DCLK, and DCLK1 where values are available. Fine-grained GFX defaults are initialized from `DpmClocks_t`. Manual OD is delegated to the common `smu_v15_0_od_edit_dpm_table()` helper.

Watermark updates validate reader/writer set counts, populate `Watermarks_t` rows for DCFCLK and SOCCLK, set watermark bitmap flags, and write the table once. Mode2 reset sends `GfxDeviceDriverReset` with `SMU_RESET_MODE_2`. VPE and UMSCH callbacks send power-up or power-down messages with instance zero.

## Dependencies

This file depends on `smu_v15_0.h` common SMU15 helpers, SMU 15.0.0 firmware headers `smu15_driver_if_v15_0_0.h`, `smu_v15_0_0_ppsmc.h`, and `smu_v15_0_0_pmfw.h`, plus `smu_cmn` table, feature, and message helpers. It assumes message control uses `smu_msg_v1_ops` and the firmware supports three argument registers for table transfers.

It also relies on common AMDGPU media-instance harvest metadata for VCN/JPEG decisions through the common helpers, and on the display/DC side providing `pp_smu_wm_range_sets` for watermark programming.

## Integration Points

The registration function is consumed by SMU device-selection code for IP 15.0.0. The callback table integrates with generic powerplay sysfs and metrics code through sensor, clock, OD, watermark, and GPU metrics callbacks. It integrates with display memory-watermark programming via `set_watermarks_table`, with multimedia power management via VCN/JPEG/VPE/UMSCH callbacks, and with common SMU15 firmware and IMU behavior through `smu_v15_0_*` helpers.

## Risks

Some wrapper helpers ignore return values from the underlying SMU15.0.0 functions and return success, notably common wrappers around DPM frequency, ultimate frequency, level count, fine-grain parameter setup, and DPM table copy. That can hide errors from callers.

Several code paths do not handle VCLK1/DCLK1 fully; wrappers explicitly skip those clock types in some cases. GFX sysfs output uses a hard-coded intermediate 1100 MHz UMD value when current frequency is not at min or max. Metrics activity scaling changes based on firmware version, so firmware-version drift can affect reported load.

Watermarks are written only once after `WATERMARKS_LOADED` is set, so later range updates may not reach firmware unless surrounding code resets the bitmap. Table-transfer correctness depends on HDP flush/invalidate and table-size agreement between driver and firmware.

## Test and Build Signals

Build success validates the SMU 15.0.0 firmware-interface structures, message IDs, and callback signatures. Runtime signals include successful SMU 15.0.0 registration as an APU, table transfer of `DPMCLOCKS`, metrics reads through sysfs and GPU metrics v3.0, watermark programming from display, DPM level printing for SOC/VCLK/DCLK/UCLK/FCLK/GFX, performance-level transitions, manual OD edits through common SMU15 OD, VPE/UMSCH power toggles, mode2 reset, GFXOFF allow/disallow on IP 15.0.0, and DPM-running detection from enabled feature masks.
