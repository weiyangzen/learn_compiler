# Research: sources/linux/drivers/gpu/drm/amd/pm/swsmu/smu11/cyan_skillfish_ppt.c

## Purpose
This file implements the Cyan Skillfish SMU11 APU PowerPlay callbacks. It provides a smaller SMU interface focused on metrics, basic clock reporting, graphics clock/voltage overdrive, DPM feature checks, and installing Cyan Skillfish-specific maps and PPT functions.

## Important APIs/Data Structures
- Limits/defaults: `CYAN_SKILLFISH_SCLK_MIN`, `CYAN_SKILLFISH_SCLK_MAX`, `CYAN_SKILLFISH_VDDC_MIN`, `CYAN_SKILLFISH_VDDC_MAX`, and `CYAN_SKILLFISH_VDDC_MAGIC`.
- User state: `cyan_skillfish_user_settings` and `cyan_skillfish_sclk_default`.
- Maps: `cyan_skillfish_dpm_features`, `cyan_skillfish_message_map`, and `cyan_skillfish_table_map`.
- Metrics and sensor functions: `cyan_skillfish_get_smu_metrics_data`, `cyan_skillfish_read_sensor`, `cyan_skillfish_get_current_clk_freq`, and `cyan_skillfish_get_gpu_metrics`.
- OD functions: `cyan_skillfish_emit_clk_levels`, `cyan_skillfish_od_edit_dpm_table`, and `cyan_skillfish_get_dpm_ultimate_freq`.
- Export: `cyan_skillfish_set_ppt_funcs`.

## Control Flow
Initialization allocates the SMU metrics table and GPU metrics driver table, then delegates common SMC table initialization to SMU11 helpers. Runtime sensor and clock callbacks fetch metrics from PMFW, convert selected units, and emit simple one-level or three-level clock displays. Overdrive edits stage SCLK/VDDC values, restore defaults, or commit by sending `RequestGfxclk`, `ForceGfxVid`, and `UnforceGfxVid` messages. The setter marks the SMU as an APU, installs the table map, assigns the interface version, and initializes message control.

## Dependencies
- Includes AMDGPU/SMU common headers, `smu_v11_0.h`, Cyan Skillfish PMFW/PPSMC headers, `smu_cmn.h`, and `soc15_common.h`.
- Depends on `smu11_driver_if_cyan_skillfish.h` metrics layout.
- Uses common SMU helpers for metrics transfer, table allocation, firmware version checks, IRQ registration, and memory/table location notification.

## Integration Points
- Built by the SMU11 Makefile and selected for Cyan Skillfish devices.
- Exposes sensor readings to AMDGPU power-management sensor callers.
- Fills `gpu_metrics_v2_2` for user-visible metrics.
- OD paths integrate with common overdrive sysfs commands while using Cyan Skillfish-specific SCLK and VDDC ranges.

## Risks
- `cyan_skillfish_user_settings` and `cyan_skillfish_sclk_default` are file-scope globals, so multiple devices would share staged settings.
- OD voltage conversion to SVI2 VID is firmware-specific and must remain aligned with PMFW expectations.
- Many clocks report only current values rather than full DPM tables, limiting generic DPM assumptions.
- The DPM-running check lazily captures the default SCLK from metrics and may depend on early PMFW readiness.

## Test/Build Signals
- Compile/link coverage comes from the SMU11 Makefile and common SMU11 helpers.
- Runtime signals include successful metrics table transfer, sensor reads, `gpu_metrics` output, and OD commit mailbox success.
