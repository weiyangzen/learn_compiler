# Research: sources/linux/drivers/gpu/drm/amd/pm/powerplay/hwmgr/vega20_hwmgr.c

## Purpose
This is the Vega20 PowerPlay hardware-manager backend. It installs the `pp_hwmgr_func` callback table, initializes Vega20 private state, uploads SMU power tables, manages DPM clocks, handles display-driven clock constraints, exposes sensors and sysfs-style clock/feature state, controls UVD/VCE power gating, and bridges thermal/fan/BACO/MP1/I2C/XGMI requests to SMU messages.

## Important APIs/Data Structures
- `vega20_hwmgr_init()` assigns `hwmgr->hwmgr_func` and `hwmgr->pptable_func`.
- `vega20_hwmgr_funcs` is the main integration table for backend init/fini, DPM enable/disable, display callbacks, OD controls, sensors, thermal, fan, BACO, MP1, and metrics.
- `struct vega20_hwmgr` from `vega20_hwmgr.h` is the backend state store; this file mutates its DPM tables, SMU feature cache, registry defaults, overdrive tables, metrics cache, watermark state, and media power-gating flags.
- SMU entry points include `smum_send_msg_to_smc_with_parameter()`, `smum_send_msg_to_smc()`, `smum_smc_table_manager()`, `vega20_enable_smc_features()`, and `vega20_get_enabled_smc_features()`.
- Public-facing callback behavior covers `read_sensor`, `emit_clock_levels`, `force_clock_level`, `force_dpm_level`, `get_gpu_metrics`, and `set_power_profile_mode`.

## Control Flow
Initialization starts at `vega20_hwmgr_init()`, after which generic PowerPlay code invokes backend callbacks. `vega20_hwmgr_backend_init()` allocates private state, sets registry defaults, derives platform capabilities, maps SMU feature IDs, reads the GPU serial number, and records descriptor defaults. `vega20_enable_dpm_tasks()` is the main bring-up path: it sets allowed feature masks, initializes and uploads the SMC PPTable, runs BTC/AFLL training, enables SMU features, clamps PCIe parameters to platform capability, notifies display state, builds DPM tables, initializes OD8 defaults, caches UMD pstate clocks, and reads the default PPT limit.

Runtime paths adjust clock bounds by writing soft/hard min/max frequencies to the SMU. Display callbacks push DCEF/UCLK/FCLK constraints and watermarks. OD paths edit the SMU overdrive table and refresh local DPM tables after commits. Sensor paths read cached or fresh `SmuMetrics_t`, direct registers, or thermal helpers. Shutdown disables SMU features and marks watermarks unloaded.

## Dependencies
This file depends on the generic PowerPlay manager (`hwmgr.h`, `hardwaremanager.h`, `amd_powerplay.h`), Vega20 SMU/BACO/thermal/pptable helpers, Atom firmware boot values, SMU11 table definitions, SOC15 register access, PCIe helper masks, interrupt registration, and common debug/assertion macros. It assumes `hwmgr->pptable` has been initialized through `vega20_pptable_funcs` before SMU table upload.

## Integration Points
The callback table is the central integration point with the rest of PowerPlay. DAL/display integration uses clock request, watermark, and display-configuration callbacks. User-space integration arrives through sysfs-like callbacks for clock levels, ppfeatures, power profiles, OD tables, fan controls, sensors, and GPU metrics. Firmware integration is through SMU messages and tables such as `TABLE_PPTABLE`, `TABLE_OVERDRIVE`, `TABLE_WATERMARKS`, and `TABLE_SMU_METRICS`.

## Risks
- Many SMU messages pack clock IDs and frequencies into bit fields; unit mismatches between kHz, 10 kHz, and MHz can silently misprogram clocks.
- Local feature state must stay synchronized with firmware feature masks, especially after manual ppfeature changes.
- Several flows assume DPM table counts are nonzero and within `MAX_REGULAR_DPM_NUMBER`.
- Overdrive range validation depends on PPT and SMU table alignment; mismatched OD setting indexes can expose invalid tuning.
- Display-driven hard minima can force high memory/fabric clocks and affect power behavior.
- The metrics cache has a very short freshness window and bypass behavior differs by caller.

## Test/Build Signals
Build signals include successful compilation against the Vega20 SMU table, register, and PowerPlay callback types. Runtime signals include successful SMU responses during DPM enable, visible `pp_dpm_*` clock levels, correct `pp_features` toggling, sensor reads for clocks/temperature/power, `gpu_metrics` population, display hotplug/watermark behavior, OD commit/restore behavior, and clean DPM disable on unload or reset.
