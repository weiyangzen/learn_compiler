# Research: sources/linux/drivers/gpu/drm/amd/pm/powerplay/hwmgr/vega12_hwmgr.h

## Purpose
`vega12_hwmgr.h` defines the private state, feature identifiers, DPM table formats, registry/default knobs, thermal and voltage constants, and the one exported VCE DPM helper used by the Vega12 PowerPlay hardware manager implementation.

## Important APIs/data structures
- `enum GNLD_*` enumerates Vega12 SMU feature slots such as GFXCLK DPM, UCLK DPM, UVD/VCE DPM, thermal, fan control, GFXOFF, clock gating, and ACG.
- `struct smu_features` tracks each feature's support, enablement, allow-list status, SMU bit id, and 64-bit feature mask.
- `struct vega12_dpm_level`, `struct vega12_dpm_state`, `struct vega12_single_dpm_table`, and `struct vega12_dpm_table` define local DPM levels and min/max constraints for GPU, memory, SOC, media, display, PHY, and PCIe clocks.
- `struct vega12_registry_data` models driver policy toggles that are treated like registry settings: feature disallows, PCIe overrides, deep-sleep support, workload policy, tuning profiles, fan/thermal options, and Auto Wattman settings.
- `struct vega12_smc_state_table` owns the SMU-facing tables cached in backend state, including `PPTable_t`, `Watermarks_t`, `SmuMetrics_t`, `DriverSmuConfig_t`, and overdrive/activity-monitor tables.
- `struct vega12_hwmgr` is the central backend object stored in `hwmgr->backend`.
- `vega12_enable_disable_vce_dpm()` is declared for use outside the C file.

## Control flow
- The header itself has no executable flow, but it defines the state transitions used by `vega12_hwmgr.c`.
- Backend initialization allocates `struct vega12_hwmgr`, fills registry defaults, maps `smu_features[]`, and initializes voltage and fan-related fields.
- DPM enable fills `dpm_table` from SMU queries and snapshots it into `golden_dpm_table`.
- Display and manual clock-control paths mutate `dpm_state` fields, then upload them to the SMU.
- Metrics paths refresh `metrics_table` and project it into `gpu_metrics_table`.

## Dependencies
- Includes `hwmgr.h` for `struct pp_hwmgr` and PowerPlay common types.
- Includes `vega12/smu9_driver_if.h` for SMU table structures and constants such as `PPTable_t`, `Watermarks_t`, `SmuMetrics_t`, and `PPCLK_COUNT`.
- Includes `ppatomfwctrl.h` for Atom firmware voltage table types.
- The public declaration depends on `bool`, `struct pp_hwmgr`, and the surrounding PowerPlay build environment.

## Integration points
- `vega12_hwmgr.c` is the primary consumer and fills almost every field.
- `vega12_thermal.c` reads `smu_features[GNLD_FAN_CONTROL]` and `smc_state_table.pp_table` for fan control setup.
- `vega12_processpptables.c` produces the `phm_ppt_v3_information` and SMU PPTable data copied into `struct vega12_smc_state_table`.
- Generic PowerPlay code indirectly observes fields such as platform capability decisions, pstate clock values, and metrics through function-table callbacks.

## Risks
- Fixed array sizes such as `MAX_REGULAR_DPM_NUMBER`, `MAX_PCIE_CONF`, and `VEGA12_MAX_LEAKAGE_COUNT` require callers to validate firmware- or BIOS-provided counts before writing.
- The feature enum order is used to derive disallowed-feature bits and display feature names; reordering would break masks and sysfs interpretation.
- Several defaults and constants are ASIC policy assumptions rather than hardware-discovered values, so incorrect defaults can expose or hide platform capabilities.
- `VEGA12_UMD_PSTATE_*` constants are used as DPM indices and require corresponding DPM tables to contain enough entries.

## Test/build signals
- Compilation validates that SMU interface structures still provide all fields embedded in `struct vega12_smc_state_table`.
- Runtime validation is indirect: successful backend init, populated DPM tables, correct ppfeature sysfs output, and nonzero GPU metrics imply this private layout is in sync with the implementation.
- Static analysis should focus on array bounds for DPM counts and feature-index-to-bitmask conversions.
