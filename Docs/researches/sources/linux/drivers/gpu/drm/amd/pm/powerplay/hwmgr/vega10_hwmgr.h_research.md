# Research: sources/linux/drivers/gpu/drm/amd/pm/powerplay/hwmgr/vega10_hwmgr.h

## Purpose

`vega10_hwmgr.h` defines the private Vega10 powerplay hardware-manager data model and declares the small set of Vega10/Tonga-compatible entry points used outside `vega10_hwmgr.c`. It is the central state contract for Vega10 DPM tables, SMU feature tracking, power states, VBIOS boot data, watermarks, OverDrive state, voltage tables, and thermal/power feature configuration.

The implementation in `vega10_hwmgr.c` stores this header's `struct vega10_hwmgr` in `hwmgr->backend` and uses it as the persistent backend state for initialization, DPM transitions, sensors, power gating, and sysfs controls.

## Important APIs/Data Structures

- Feature identifiers:
  - `GNLD_*` enum values index `struct smu_features smu_features[GNLD_FEATURES_MAX]`.
  - `GNLD_DPM_MAX` marks the range of core DPM features.
  - `SMC_DPM_FEATURES` is the bitmap used for bulk DPM start/stop operations.
- Core feature state:
  - `struct smu_features` tracks whether a firmware feature is supported, enabled, its firmware bit id, and its local bitmap.
- Power-state structures:
  - `struct vega10_performance_level` stores SOC, graphics, and memory clocks.
  - `struct vega10_power_state` stores UVD/VCE clocks, DC compatibility, threshold data, and up to `VEGA10_MAX_HARDWARE_POWERLEVELS` performance levels.
- DPM structures:
  - `struct vega10_dpm_level`, `struct vega10_dpm_state`, `struct vega10_single_dpm_table`, `struct vega10_pcie_table`, and `struct vega10_dpm_table` model clock levels and PCIe levels.
- Firmware table state:
  - `struct vega10_smc_state_table` contains boot/max levels, GPIO settings, `PPTable_t`, `Watermarks_t`, `AvfsTable_t`, and `AvfsFuseOverride_t`.
- Policy and configuration:
  - `struct vega10_registry_data` captures feature gates and tunables derived from `hwmgr->feature_mask` and defaults.
  - `struct vega10_odn_dpm_table` and `struct vega10_odn_fan_table` carry OverDrive clock/voltage and fan settings.
- Main backend:
  - `struct vega10_hwmgr` aggregates DPM tables, registry settings, boot state, voltage tables, watermarks, power-gating state, SMU feature state, telemetry configuration, memory channel info, and custom profile data.
- Extern/prototype surface:
  - `vega10_update_vce_dpm()`
  - `vega10_update_uvd_dpm()`
  - `vega10_update_samu_dpm()`
  - `vega10_update_acp_dpm()`
  - `vega10_enable_disable_vce_dpm()`
  - `vega10_hwmgr_init()`
  - Several Tonga-named compatibility declarations remain for shared code paths.

## Control Flow

This header has no runtime control flow. It defines the state layout that runtime code mutates:

1. `vega10_hwmgr_backend_init()` allocates `struct vega10_hwmgr` and stores it in `hwmgr->backend`.
2. Initialization helpers populate registry defaults, SMU feature tables, DPM tables, voltage tables, SMC state tables, and OverDrive defaults.
3. DPM and power-state operations update the tables and the `smu_features[].enabled` bits.
4. Shutdown frees the backend and related dynamic state.

## Dependencies

- `hwmgr.h` for the common hardware-manager types.
- `smu9_driver_if.h` and `vega10_ppsmc.h` for SMU9/Vega10 firmware-facing table and message definitions.
- `ppatomctrl.h` and `ppatomfwctrl.h` for VBIOS/ATOM firmware control structures.
- `vega10_powertune.h` for power containment and tuning integration.

## Integration Points

- `vega10_hwmgr.c` consumes nearly every structure in this header, especially `struct vega10_hwmgr`.
- Firmware table upload paths use `PPTable_t`, `Watermarks_t`, AVFS tables, and DPM level arrays embedded here.
- Display integration uses `struct vega10_display_timing`, watermark flags, and display clock dependency tables.
- Media power gating uses `uvd_power_gated`, `vce_power_gated`, and exported VCE/UVD DPM helpers.
- OverDrive sysfs paths use the ODN clock/voltage tables and fan table.
- BACO integration is indirect: the backend state includes `struct vega10_bacos`, while actual BACO callbacks are wired in `vega10_hwmgr.c`.

## Risks

- `MAX_REGULAR_DPM_NUMBER`, `MAX_PCIE_CONF`, and fixed array sizes require all population code to respect counts. Bad VBIOS data or missing validation can cause out-of-bounds writes.
- `struct vega10_hwmgr` is broad shared mutable state. Incorrect ordering between initialization, DPM updates, OverDrive edits, and shutdown can leave stale firmware tables or feature flags.
- Several fields mirror firmware state in software (`smu_features[].enabled`, DPM soft min/max levels). Divergence from real SMU state can mislead sysfs and transition logic.
- The header exposes Tonga-named externs in a Vega10 header, which may confuse ownership and should be treated as compatibility surface rather than Vega10-local implementation.

## Test/Build Signals

- Build signal: `vega10_hwmgr.c` compiles only if all firmware table types and constants included here match the implementation.
- ABI/layout signal: firmware table uploads rely on `PPTable_t`, `Watermarks_t`, and AVFS structures having the expected layout from SMU headers.
- Runtime signal: successful DPM enable, power-state transitions, sensor reads, fan control, and OverDrive edits validate that backend state is populated consistently.
- Static risk signal: any change to enum ordering or `GNLD_FEATURES_MAX` must be checked against feature-name arrays and SMU feature indexing in `vega10_hwmgr.c`.
