# Research: sources/linux/drivers/gpu/drm/amd/pm/swsmu/smu15/smu_v15_0_8_ppt.c

## Purpose

This file implements the SMU 15.0.8 PPT callbacks for a high-end discrete/accelerator-oriented SMU15 platform. It maps SMU 15.0.8 messages, features, tables, and clocks; initializes PM status, metrics, system metrics, GPU metrics, and temperature metrics tables; derives a driver PPTable from PMFW static metrics; builds DPM tables; exposes sensor, GPU metrics, PM metrics, temperature metrics, power-limit, fast-PPT, and OD controls; handles MP1 interrupts and mode2 reset; and registers `smu_v15_0_8_ppt_funcs`.

## Important APIs and Data Structures

The registration API is `smu_v15_0_8_set_ppt_funcs(struct smu_context *smu)`. It installs `smu_v15_0_8_ppt_funcs`, the clock/feature/table maps, SMU 15.0.8 message-control registers, temperature metric callbacks, and `SMU15_DRIVER_IF_VERSION_SMU_V15_0_8`.

Important callbacks include `init_allowed_features`, `init_smc_tables`, `fini_smc_tables`, `set_default_dpm_table`, `check_fw_status`, `set_driver_table_location`, `set_tool_table_location`, `notify_memory_pool_location`, `system_features_control`, `get_enabled_mask`, `register_irq_handler`, `setup_pptable`, `wait_for_event`, `get_pm_metrics`, `mode2_reset`, `get_dpm_ultimate_freq`, `get_gpu_metrics`, `get_unique_id`, `get_power_limit`, `set_power_limit`, `get_ppt_limit`, `emit_clk_levels`, `read_sensor`, `populate_umd_state_clk`, `set_performance_level`, `od_edit_dpm_table`, and `get_thermal_temperature_range`.

The file uses `MetricsTable_t`, `StaticMetricsTable_t`, `SystemMetricsTable_t`, a local `PPTable_t` cache, `struct smu_15_0_dpm_context`, `struct smu_v15_0_8_gpu_metrics`, `struct smu_v15_0_8_baseboard_temp_metrics`, `struct smu_v15_0_8_gpuboard_temp_metrics`, `struct amdgpu_pm_metrics`, `struct smu_table`, `struct smu_feature_bits`, `struct smu_power_context`, and AMDGPU FRU, UID, XGMI, UMC, VCN, and GFX instance metadata.

## Control Flow

Initialization sets up PM status, SMU metrics, and PMFW system metrics tables, allocates metrics and PPTable caches, initializes driver-table caches for GPU metrics and temperature metrics, initializes a cached PMFW system metrics table, and allocates SMU15 DPM context plus DPM policy context. Finalization tears down temperature metrics, system metrics cache, the metrics lock, and then delegates common SMU15 table cleanup.

Unlike VBIOS-driven PPTable paths, `setup_pptable` is mostly a placeholder and sets only thermal-controller type. The effective driver PPTable is built later by `smu_v15_0_8_set_driver_pptable()`, which requests static metrics, obtains metrics-table version, converts Q10 firmware values into MHz/power/temperature fields, records public serial numbers into AMDGPU UID storage, populates FRU product data, records fast-PPT limits, PLDM version, board voltage, XGMI max speed/width, and marks the PPTable initialized.

Default DPM setup first builds the driver PPTable, then constructs cached DPM tables. GFX, FCLK, and GL2CLK are fine-grained two-level tables using min/max values; UCLK is a discrete table from the PPTable frequency array; SOC, VCLK, and DCLK are single-level tables.

Metrics reads are split by purpose. `smu_v15_0_8_get_metrics_table_internal()` requests `GetMetricsTable`, invalidates HDP, copies from the shared driver table into the metrics cache, and uses `metrics_lock` plus a timeout cache. System metrics use a separate cached table and `GetSystemMetricsTable`. Static metrics use `GetStaticMetricsTable` and feed PPTable construction.

Sensor reads expose GPU and memory activity, input power, hotspot and HBM memory temperatures, GFX/UCLK clocks in 10 KHz units, board voltage, node power metrics, global PPT residency, and max node power limit placeholder. GPU metrics fill a custom SMU 15.0.8 v1.9-style structure with per-XCC clocks/activity, MID/AID/XCD temperatures, HBM temperatures, power, bandwidth, energy, throttler residencies, XGMI status, and firmware timestamp. PM metrics returns raw PMFW metrics with a common header containing MP1 discovery, PMFW, and PM metrics versions.

Clock and OD control is constrained to manual mode for user-set ranges. GFX soft min/max uses dedicated SMU 15.0.8 messages; UCLK uses the common SMU15 soft frequency helper and supports only max changes. Auto performance level restores default GFX and UCLK ranges and resets custom levels. OD edit validates staged GFX min/max and UCLK max, supports restore and commit, and rejects unsupported commands.

IRQ registration adds an MP1 interrupt source for `IH_INTERRUPT_ID_TO_DRIVER` outside SR-IOV VF mode. The process callback acknowledges SMU-to-host interrupts, increments throttling counters on thermal throttling context IDs, stores firmware-provided throttle status when logging is enabled and rate-limited, and schedules throttling logging work. Mode2 reset sends an async GFX reset message, waits, then polls for acknowledgement under the message-control lock.

## Dependencies

This file depends on SMU 15.0.8 generated firmware headers (`smu_v15_0_8_pmfw.h`, `smu15_driver_if_v15_0_8.h`, `smu_v15_0_8_ppsmc.h`), MP1 register headers for IP 15.0.8, common SMU15 helpers from `smu_v15_0.h`, `smu_cmn` messaging/table/cache helpers, AMDGPU FRU EEPROM support, AMDGPU UID/XGMI/UMC/GFX instance helpers, RAS interrupt state, and Linux firmware/PCI support.

The implementation assumes firmware Q10 fixed-point encoding for many metric and static fields. It also assumes the common driver table is the staging area for metrics copies after PMFW export messages.

## Integration Points

The callback table integrates this file with generic SWSMU setup, sysfs clock and OD controls, sensor reads, GPU metrics, raw PM metrics, thermal range reporting, power-limit management, fast-PPT limit management, reset handling, MP1 interrupt handling, runtime driver unload notification, common table-address notification, and common SMU15 finalization.

Hardware inventory integration is broader than the other SMU15 PPT file: static metrics populate AMDGPU UID records for SOC/MID/AID/XCD, FRU product strings, PLDM version, board voltage, and XGMI topology limits.

## Risks

The clock map contains a TODO and currently maps only UCLK, so additional common clock types rely on direct local handling rather than full common mapping. `setup_pptable` is also marked TODO and does not retrieve a conventional PPTable; the driver PPTable is reconstructed from static metrics, so any missing static metric field can affect DPM, thermal, power, UID, or FRU behavior.

The enabled-feature comment says SMU 15 returns 128 bits, but the function requests two output args and populates the default feature count. Any firmware expansion beyond the consumed bits could be lost. Several paths return `-EOPNOTSUPP` for unsupported fast PPT or determinism features, and node max power currently returns zero as a placeholder.

Metrics and temperature reporting depend on instance masks and active UMC masks. Invalid masks are warned about, but mask interpretation errors could misreport per-HBM or per-XCC data. Mode2 reset uses async messaging and polling under the message lock, making timeout behavior important during GPU reset. Manual OD rejects `min >= max`, so callers restoring equal single-level UCLK-like ranges need to use the intended restore paths.

## Test and Build Signals

Build success validates SMU 15.0.8 generated structures, local metric structures, MP1 register symbols, FRU helpers, and callback signatures. Runtime validation should cover static metrics extraction, driver PPTable initialization, UID/FRU/PLDM/XGMI population, DPM table construction, raw PM metrics sizing and header fields, GPU metrics output across MID/AID/XCD/HBM/XGMI configurations, temperature metrics support for baseboard and GPU board, sensor reads, PMFW system metrics cache, node power and global PPT residency sensors, power-limit and fast-PPT paths, manual OD edit/commit/restore, auto performance-level restoration, MP1 thermal interrupt logging, mode2 reset acknowledgement, SR-IOV bypasses, and firmware status polling.
