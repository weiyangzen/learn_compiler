# Research: sources/linux/drivers/gpu/drm/amd/pm/powerplay/hwmgr/vega10_hwmgr.c

## Purpose

`vega10_hwmgr.c` is the main Vega10 powerplay hardware-manager implementation. It initializes the Vega10 backend, derives platform capabilities, builds DPM and firmware tables from VBIOS/pptable data, coordinates SMU feature enablement, manages power-state transitions, exposes sensor/sysfs hooks, handles fan and thermal controls, supports OverDrive editing, and wires all of this into the common `pp_hwmgr_func` interface.

The file is the integration center for this group: it includes `vega10_hwmgr.h`, `vega10_inc.h`, and `vega10_baco.h`, then registers `vega10_baco_set_state()` as the ASIC BACO setter.

## Important APIs/Data Structures

- Public entry point:
  - `vega10_hwmgr_init(struct pp_hwmgr *hwmgr)` assigns `hwmgr->hwmgr_func`, `hwmgr->pptable_func`, and for passthrough calls `vega10_baco_set_cap()`.
- Hardware-manager function table:
  - `vega10_hwmgr_funcs` maps common powerplay operations to Vega10 implementations, including backend init/fini, DPM enable/disable, power-state set, sensors, fan control, display clocks, watermarks, UVD/VCE power gating, OverDrive, BACO get/set, ppfeature get/set, and MP1 state handling.
- Backend state:
  - `struct vega10_hwmgr` from the header is allocated into `hwmgr->backend` by `vega10_hwmgr_backend_init()`.
- Firmware-facing state:
  - `PPTable_t`, `Watermarks_t`, `AvfsTable_t`, and `AvfsFuseOverride_t` are populated in `data->smc_state_table` and uploaded through `smum_smc_table_manager()`.
- DPM and power-state state:
  - `struct vega10_dpm_table`, `struct vega10_power_state`, and `struct smu_features` drive clock levels, soft min/max levels, and firmware feature masks.
- User-facing controls:
  - Sensor reads use `AMDGPU_PP_SENSOR_*`.
  - Clock level emission and forced levels use `enum pp_clock_type` and `enum amd_dpm_forced_level`.
  - OverDrive editing uses `enum PP_OD_DPM_TABLE_COMMAND`.

## Control Flow

Backend initialization:

1. `vega10_hwmgr_init()` installs the Vega10 function tables.
2. `vega10_hwmgr_backend_init()` allocates `struct vega10_hwmgr`, sets workload defaults, derives registry defaults from `hwmgr->feature_mask`, detects voltage-control modes, builds telemetry configuration, sets platform caps, initializes SMU feature metadata, completes dependency tables, pulls max clock/voltage limits from the pptable, and records OverDrive/fan/memory-channel defaults for non-VF operation.

DPM and firmware table bring-up:

1. `vega10_enable_dpm_tasks()` optionally enables PCC limit, configures telemetry, constructs voltage tables, and initializes the SMC table.
2. `vega10_init_smc_table()` builds default DPM tables, initializes ODN state when enabled, copies voltage/DPM modes into `PPTable_t`, populates ULV, PCIe link, graphics, memory, SOC, display, VCE, UVD, AVFS, and GPIO table fields, records VBIOS boot clocks/voltages, uploads `PPTABLE`, enables AVFS, and enables ACG.
3. `vega10_start_dpm()` enables supported DPM firmware features and related LED/ACDC behavior.
4. Thermal, VR-hot, deep-sleep, power containment, power-control, and ULV features are enabled around the DPM start sequence.

Power-state transition:

1. `vega10_apply_state_adjust_rules()` adjusts requested clocks for AC/DC limits, display minimums, stable pstate, multi-monitor memory switching constraints, and latency constraints.
2. `vega10_set_power_state_tasks()` finds requested DPM clocks, repopulates SCLK/MCLK/SOCCLK tables if needed, generates DPM enable masks, updates SCLK interrupt thresholds, uploads `PPTABLE`, and updates AVFS.
3. Soft min/max levels are pushed to SMC with messages such as `PPSMC_MSG_SetSoftMinGfxclkByIndex`, `PPSMC_MSG_SetSoftMaxUclkByIndex`, and `PPSMC_MSG_SetSoftMaxSocclkByIndex`.

Runtime controls:

- `vega10_read_sensor()` handles clock, load, temperature, power, VDDGFX, UVD/VCE power, and enabled-feature sensor queries.
- Display paths request DCEF/DISP/PIX/PHY clocks, update UCLK fast switching, upload watermarks, and notify the SMC of display count changes.
- Forced DPM paths clamp SCLK/MCLK/SOCCLK to high, low, automatic, manual, or profile levels.
- OverDrive paths edit SCLK/MCLK voltage tables, validate ranges, update SOC voltage dependencies, and mark DPM tables for commit.
- Shutdown paths disable thermal, power containment, DIDT, AVFS, DPM, deep sleep, ULV, ACG, and PCC limit, then clear watermark loaded state.

## Dependencies

- Common kernel support: delay, module, PCI, allocation.
- Common AMD powerplay infrastructure: `hwmgr.h`, `amd_powerplay.h`, `hardwaremanager.h`, `pp_debug.h`, `ppinterrupt.h`, `pp_overdriver.h`, and thermal/fan helpers.
- ATOM/VBIOS control: `ppatomfwctrl.h`, `atomfirmware.h`, `vega10_processpptables.h`, and `vega10_pptable.h`.
- SMU and firmware interface: `smu9.h`, `smu9_driver_if.h`, `vega10_smumgr.h`, `vega10_ppsmc.h` through included headers, and SMC message helpers.
- Register access: `vega10_inc.h`, `soc15_common.h`, SMUIO offsets/masks, and PCIe helper macros.
- Local Vega10 modules: `vega10_powertune.h`, `vega10_thermal.h`, and `vega10_baco.h`.

## Integration Points

- Function-table integration is explicit in `vega10_hwmgr_funcs`; this is how the broader powerplay core reaches the Vega10 implementation.
- BACO integration:
  - `.get_bamaco_support = smu9_get_bamaco_support`
  - `.get_asic_baco_state = smu9_baco_get_state`
  - `.set_asic_baco_state = vega10_baco_set_state`
  - `vega10_hwmgr_init()` calls `vega10_baco_set_cap()` for passthrough devices.
- Firmware integration uses `smum_send_msg_to_smc()`, `smum_send_msg_to_smc_with_parameter()`, and `smum_smc_table_manager()` for feature toggles, clock requests, DPM limits, telemetry, table uploads, and MP1 unload preparation.
- Display integration uses `hwmgr->display_config`, DAL clock requests, watermark tables, and display-count SMC messages.
- Sysfs/user integration is through clock-level emission, ppfeature get/set, power profile get/set, OverDrive get/set/edit hooks, and sensor reads.
- Media power gating integrates UVD/VCE gate state with their DPM feature enablement.

## Risks

- Initialization order is fragile. Voltage-control detection, dependency table completion, DPM default setup, and SMC table population must occur before DPM tasks and power-state updates.
- Software feature flags can diverge from firmware if an SMC command partially fails after local state is updated. Several paths set `enabled` bits before or around SMC calls.
- Fixed-size DPM and firmware arrays depend on pptable counts being valid. Some paths assert counts, but many table population loops assume firmware table limits match local constants.
- `vega10_display_configuration_changed_task()` asserts on `result` after watermark upload in a way that appears inverted: it calls `PP_ASSERT_WITH_CODE(result, "Failed to update WMTABLE!", return -EINVAL);`, so this deserves review if behavior is being modified.
- OverDrive edits modify DPM and voltage dependency tables in memory, then rely on commit/update paths to repopulate and upload firmware tables. Invalid state can persist until later validation if callers mix edit/commit sequences incorrectly.
- VF and passthrough paths bypass parts of initialization and DPM handling. Any change must preserve `hwmgr->not_vf`, `hwmgr->pp_one_vf`, and `amdgpu_passthrough()` conditionals.
- Many runtime paths assume `hwmgr->backend`, `hwmgr->pptable`, and `hwmgr->display_config` are valid.

## Test/Build Signals

- Build signal: this file exercises most of the Vega10 powerplay type surface, including SMU tables, VBIOS structures, register masks, powerplay function-table signatures, and thermal/fan helper prototypes.
- Initialization signal: driver load should allocate the backend, derive platform caps, read SMU version/serial, complete dependency tables, and initialize DPM defaults without assertions.
- DPM signal: enabling dynamic state management should upload `PPTABLE`, enable supported SMU features, and populate UMD pstate clocks.
- Runtime signal: sysfs clock levels should show current SCLK/MCLK/SOCCLK/DCEF/PCIe levels; sensors should return clocks, temperatures, power, and feature masks; display changes should update watermarks and display count.
- Power transition signal: requested power states should adjust for display and AC/DC limits, then update SMC soft min/max levels without failed SMC messages.
- Shutdown signal: disabling DPM and power-off should turn off firmware features and clear `WaterMarksLoaded`.
- BACO signal: through the function table, BACO state get/set should route to SMU9 get-state and `vega10_baco_set_state()` successfully on supported hardware.
