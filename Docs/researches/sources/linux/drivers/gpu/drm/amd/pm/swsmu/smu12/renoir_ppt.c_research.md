# Research: sources/linux/drivers/gpu/drm/amd/pm/swsmu/smu12/renoir_ppt.c

## Purpose
`renoir_ppt.c` implements Renoir APU-specific SMU12 PPT behavior. It maps generic SMU operations to Renoir firmware messages and provides callbacks for SMC table setup, DPM clock reporting, performance-level forcing, overdrive, watermarks, VCN/JPEG/SDMA/GFX power management, sensors, SmartShift-related power-share metrics, GPU metrics export, and feature-mask handling.

## Important APIs/Data Structures
- `renoir_message_map`, `renoir_clk_map`, `renoir_table_map`, `renoir_workload_map`, and `renoir_throttler_map` define firmware message IDs, clock IDs, table availability, workload bits, and independent throttling labels.
- `renoir_ppt_funcs` is the callback table installed by `renoir_set_ppt_funcs`.
- `renoir_init_smc_tables` initializes SMU tables for watermarks, DPM clocks, SMU metrics, and the GPU metrics driver cache.
- Clock logic uses `DpmClocks_t`, `SmuMetrics_t`, Renoir UMD pstate macros, and common SMU12 soft-frequency programming.
- Sensor and GPU metrics paths translate firmware metrics into `amd_pp_sensors` outputs and `gpu_metrics_v2_2`.

## Control Flow
`renoir_set_ppt_funcs` installs callback pointers, maps, APU mode, SMU12 driver interface version, and SMU12 message control. Initialization allocates local clocks, metrics, watermarks, and GPU metrics structures. `set_default_dpm_table` then pulls the DPM clocks table from firmware via the common SMU12 update helper. Clock sysfs paths read current metrics, use DPM clock tables for discrete levels, and synthesize a three-level GFXCLK view from firmware min/current/max values.

Performance-level control dispatches high/low/auto/profile modes into either forced min/max ranges or fixed Renoir UMD profile frequencies. Watermark updates copy display-provided ranges into `Watermarks_t` and write the firmware table when first available. Sensors refresh the metrics table and report load, clocks, voltage, power, temperature, and SmartShift APU/dGPU share.

## Dependencies
This file depends on SMU12 common helpers in `smu_v12_0.c`, Renoir firmware interface headers, `smu_cmn`, AMDGPU PM state, and firmware-provided DPM/metrics table layouts. Feature checks use common SMU feature helpers, while some behavior is hardcoded for APUs because Renoir firmware does not expose all feature-mask interfaces.

## Integration Points
Renoir integration starts with `renoir_set_ppt_funcs`. The common SMU framework calls the installed `pptable_funcs` for firmware status/version checks, GFXOFF control, SDMA power gating, DPM table setup, clock/power profile sysfs operations, VCN/JPEG gating, watermarks from display, GPU metrics, overdrive, VBIOS boot values, and mode2 reset. Display code consumes `get_dpm_clock_table` and `set_watermarks_table`.

## Risks
- Several firmware-version and IP-version checks affect power-unit conversion and feature behavior; wrong thresholds can misreport power.
- `renoir_is_dpm_running` returns true whenever not suspended because firmware lacks a feature-mask API, so callers cannot rely on it as a precise hardware-state probe.
- DPM level ordering for memory/fabric clocks is reversed in some paths, making indexing mistakes likely.
- Profile handling sends several SMC messages in sequence; partial failure can leave clocks only partly forced.
- The misspelled helper name `renior_set_dpm_profile_freq` is harmless for C linkage because it is static, but it is easy to overlook during maintenance.

## Test/Build Signals
Build signals include successful compilation of Renoir SMU12 objects and resolved `renoir_set_ppt_funcs`. Runtime signals include working DPM clock sysfs output, successful watermarks table writes, VCN/JPEG power transitions, valid sensor values for load/temperature/voltage/power, GPU metrics v2.2 export, overdrive acceptance only in manual mode, and GFXOFF status/control through SMU12 helpers.
