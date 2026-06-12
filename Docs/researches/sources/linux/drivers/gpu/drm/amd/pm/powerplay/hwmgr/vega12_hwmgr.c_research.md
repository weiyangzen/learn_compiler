# Research: sources/linux/drivers/gpu/drm/amd/pm/powerplay/hwmgr/vega12_hwmgr.c

## Purpose
`vega12_hwmgr.c` is the Vega12 PowerPlay hardware-manager backend. It installs the `pp_hwmgr_func` table for Vega12, initializes per-ASIC power-management state, uploads the SMU PowerPlay table, enables and disables SMU features, discovers DPM clock tables, applies display and power-gating constraints, exposes sensor and clock-level queries, and bridges common PowerPlay operations to Vega12-specific SMU messages and SOC15 registers.

## Important APIs/data structures
- `vega12_hwmgr_init()` is the public initializer that assigns `hwmgr->hwmgr_func = &vega12_hwmgr_funcs` and `hwmgr->pptable_func = &vega12_pptable_funcs`.
- `vega12_hwmgr_backend_init()` allocates `struct vega12_hwmgr`, seeds registry defaults, sets platform capabilities, initializes SMU feature metadata, records CU count and fan defaults, and decides whether the driver controls GFXOFF.
- `vega12_enable_dpm_tasks()` is the main DPM bring-up sequence: display count notification, allowed feature mask, PPTable upload, ACG BTC, all-feature enable, PCIe override, power control, clock range discovery, ODN defaults, DPM table setup, and UMD pstate clock population.
- `vega12_dpm_table`, `vega12_single_dpm_table`, and `vega12_dpm_state` hold discovered clock levels and soft/hard min/max bounds for GFX, memory, SOC, display, media, and PCIe clocks.
- `vega12_smc_state_table` stores the runtime SMU-facing `PPTable_t`, watermark table, metrics table, driver config, activity coefficients, AVFS tables, and overdrive table.
- Sensor-facing helpers include `vega12_read_sensor()`, `vega12_get_metrics_table()`, `vega12_get_gpu_power()`, current GFX/MCLK readers, and `vega12_get_gpu_metrics()`.
- User-control helpers include `vega12_force_clock_level()`, `vega12_dpm_force_dpm_level()`, `vega12_get_ppfeature_status()`, `vega12_set_ppfeature_status()`, and fan-control mode wrappers around `vega12_thermal.c`.

## Control flow
- Initialization starts with `vega12_hwmgr_init()`, after which the generic PowerPlay layer calls backend init and PPTable initialization through the installed function tables.
- Backend init allocates private state, calls `vega12_set_default_registry_data()`, derives platform capability bits, maps each `GNLD_*` feature to an SMU feature bit, asks the SMU for serial number halves, and stores defaults used by later DPM and fan paths.
- DPM enable calls SMU messages in a strict order: set display count to zero, program allowed feature masks, copy the AtomBIOS SMU PPTable into `data->smc_state_table.pp_table`, upload it through `smum_smc_table_manager()`, run ACG BTC, enable all SMU features, clamp PCIe levels to host-supported generation and lane width, fetch clock ranges, and populate local DPM tables from `PPSMC_MSG_GetDpmFreqByIndex`.
- DPM limit changes update the cached DPM state first, then send `PPSMC_MSG_SetSoftMinByFreq`, `SetSoftMaxByFreq`, or `SetHardMinByFreq` messages for the relevant `PPCLK_*`.
- Display changes can force UCLK high before reconfiguration, upload watermarks if staged, notify the SMU of display count, set display-clock hard minimums, and adjust DPM ranges to honor DAL memory-clock requirements.
- Sensor reads either query direct SMU messages, cached/exported `SmuMetrics_t`, thermal registers via `vega12_thermal_get_temperature()`, or private power-gating booleans.
- Shutdown/power-off disables all SMU features and clears the watermark-loaded bit; MP1 unload sends `PPSMC_MSG_PrepareMp1ForUnload`.

## Dependencies
- Depends on the shared PowerPlay hardware-manager interfaces from `hwmgr.h`, `amd_powerplay.h`, `hardwaremanager.h`, and common PP helpers.
- Depends on Vega12 SMU messaging and table contracts from `vega12_smumgr.h`, `vega12_ppsmc.h`, `vega12/smu9_driver_if.h`, and the local private layout in `vega12_hwmgr.h`.
- Depends on AtomBIOS/Atom firmware helpers through `ppatomfwctrl.h`, `atomfirmware.h`, `vega12_processpptables.h`, and `vega12_pptable.h`.
- Depends on thermal and BACO helpers through `vega12_thermal.h` and `vega12_baco.h`.
- Uses SOC15 and PCIe register access macros from `vega12_inc.h`, `soc15_common.h`, `amd_pcie_helpers.h`, and `pppcielanes.h`.

## Integration points
- The `pp_hwmgr_func` table is the integration surface consumed by the generic AMD PowerPlay layer for DPM lifecycle, clocks, sensors, display updates, power gating, BACO, IRQ setup, thermal control, MP1 state, and GPU metrics.
- `vega12_processpptables.c` supplies `vega12_pptable_funcs`, which must run before `vega12_init_smc_table()` can copy and upload `pptable_information->smc_pptable`.
- `vega12_thermal.c` supplies thermal controller start/stop, fan speed, fan mode, and temperature read paths referenced by the function table.
- `vega12_smumgr` supplies the low-level SMU table manager, SMU feature enable/disable, enabled-feature mask query, and message transport that almost every runtime path uses.
- Display Manager calls into the watermarks, display clock request, pre/post display configuration, and clock-adjust rules hooks.

## Risks
- `vega12_populate_umdpstate_clocks()` indexes `dpm_levels[gfx_dpm_table->count]` and `dpm_levels[mem_dpm_table->count]`, which is one past the last valid entry if `count` is a number of populated levels.
- Several clock-force paths derive indices from caller masks and do not consistently validate the lower bound and upper bound for every clock type before indexing DPM tables.
- The DPM table setup assumes SMU-reported level counts fit `MAX_REGULAR_DPM_NUMBER`; some paths validate, but `vega12_setup_single_dpm_table()` itself writes up to `num_of_levels` without an explicit cap check.
- `vega12_display_configuration_changed_task()` uses `PP_ASSERT_WITH_CODE(result, "Failed to update WMTABLE!", return -EINVAL);`, which appears inverted because a nonzero result normally represents failure.
- Many operations require live SMU firmware behavior and hardware registers; failures are often reported only as `-EINVAL` or `-1`, which can make root-cause diagnosis difficult.
- A number of overdrive, power profile, and performance-level hooks are stubs or disabled under `#if 0`, so callers may see formally present but behaviorally incomplete features.

## Test/build signals
- Build coverage should confirm the function table signatures still match `struct pp_hwmgr_func` and that the Vega12 SMU/PPTable structures match the included SMU interface headers.
- Runtime bring-up signal is successful execution of `vega12_enable_dpm_tasks()` without SMU message errors and with populated `data->dpm_table` entries.
- Sysfs/debug validation can inspect emitted clock levels, ppfeature status, forced DPM levels, fan mode, and GPU metrics.
- Hardware validation should exercise display hotplug/reconfiguration, UVD/VCE power gating, BACO hooks, GFXOFF control, PP feature masks, thermal startup, and sensor reads while checking SMU responses and register state.
