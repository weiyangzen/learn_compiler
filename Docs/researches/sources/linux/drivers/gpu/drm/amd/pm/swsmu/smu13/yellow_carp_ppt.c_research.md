# Research: sources/linux/drivers/gpu/drm/amd/pm/swsmu/smu13/yellow_carp_ppt.c

## Purpose
This file implements the Yellow Carp SMU 13 APU powerplay backend. It provides APU-specific message mappings, feature and table mappings, table allocation, sensor reads, GPU metrics, watermarks, GFXOFF status, media power gating, DPM clock reporting and limiting, overdrive SCLK controls, and performance-level handling.

## Important APIs and Data Structures
- `yellow_carp_set_ppt_funcs(struct smu_context *smu)` is the exported binder. It installs `yellow_carp_ppt_funcs`, marks `smu->is_apu = true`, assigns feature/table maps, sets `SMU13_YELLOW_CARP_DRIVER_IF_VERSION`, and initializes SMU 13 message control.
- `yellow_carp_ppt_funcs` provides callbacks for firmware checks, SMU table lifecycle, VBIOS boot values, VCN/JPEG power gating, sensors, DPM, watermarks, GPU metrics, GFXOFF, mode2 reset, overdrive, and fine-grain GFX clock parameters.
- Firmware-facing structures include `SmuMetrics_t`, `DpmClocks_t`, and `Watermarks_t`.
- The local `yellow_carp_dpm_features` mask describes feature bits required for DPM-running checks.
- `yellow_carp_message_map`, `yellow_carp_feature_mask_map`, and `yellow_carp_table_map` translate common SMU identifiers to Yellow Carp firmware identifiers.

## Control Flow
The backend is selected by calling `yellow_carp_set_ppt_funcs`. During SMU init, `yellow_carp_init_smc_tables` declares firmware table sizes, allocates CPU-side `clocks_table`, `metrics_table`, and `watermarks_table`, and initializes a cached `gpu_metrics_v2_1` driver table. Shutdown runs the symmetric free path in `yellow_carp_fini_smc_tables`.

Feature control is conservative on unload: `yellow_carp_system_features_control(false)` sends `PrepareMp1ForUnload` unless the device is in S0ix. `yellow_carp_post_smu_init` enables GFXOFF after SMU init. VCN and JPEG callbacks send power up/down messages. Mode2 reset is routed through `GfxDeviceDriverReset`.

Sensor and metrics paths call `smu_cmn_get_metrics_table` and translate firmware metrics into AMDGPU sensor units. Clock queries mostly read `DpmClocks_t`; GFX clock current values come from metrics while min/max defaults come from the clocks table. Performance-level changes compute per-clock min/max limits and send hard-min/soft-max firmware messages.

## Dependencies
The file depends on common AMDGPU SMU headers, `smu_v13_0.h`, Yellow Carp firmware interfaces (`smu13_driver_if_yellow_carp.h`, `smu_v13_0_1_ppsmc.h`, `smu_v13_0_1_pmfw.h`), and `smu_cmn` helper routines. It also uses SOC15 register access for GFXOFF status through SMUIO registers.

## Integration Points
- The SMU core calls `yellow_carp_ppt_funcs` for APU power-management operations once the setter binds the context.
- Display code can provide watermarks via `set_watermarks_table`, which writes the firmware watermarks table once.
- User-visible interfaces include clock level sysfs output, manual SCLK overdrive, GPU metrics, hwmon-style sensors, SmartShift share sensors, GFXOFF status, and forced performance levels.
- Media blocks integrate through `dpm_set_vcn_enable` and `dpm_set_jpeg_enable`.

## Risks
- The code assumes Yellow Carp clock-table layouts and IP version-specific UMD pstate defaults; wrong MP1 IP detection can produce misleading profile clocks.
- Watermarks are only written once after `WATERMARKS_LOADED`; later changes may be ignored unless surrounding code clears the bitmap.
- Manual overdrive edits are allowed only in `AMD_DPM_FORCED_LEVEL_MANUAL`, and state is kept in `smu->gfx_actual_*`; failures during commit can leave cached limits different from firmware limits.
- Some DPM helper paths return defaults or success for unsupported clock types, so caller validation matters.
- SmartShift percentage calculations depend on nonzero STAPM limits and unit conversions between mW and W.

## Test and Build Signals
- Build validation requires the Yellow Carp firmware interface headers and SMU 13 common code to compile together.
- Runtime health signals include successful SMU table allocation, `is_dpm_running` matching enabled feature masks, valid `DPMCLOCKS` download, readable `gpu_metrics_v2_1`, working GFXOFF status reads, and successful VCN/JPEG power-gate messages.
- Hardware validation should cover S0ix unload behavior, SmartShift sensors, watermarks, mode2 reset, manual SCLK overdrive, and IP versions 13.0.1, 13.0.3, and 13.0.8 profile defaults.
