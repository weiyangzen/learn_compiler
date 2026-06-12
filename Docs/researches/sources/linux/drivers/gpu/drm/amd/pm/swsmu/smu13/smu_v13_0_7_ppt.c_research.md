# Research: sources/linux/drivers/gpu/drm/amd/pm/swsmu/smu13/smu_v13_0_7_ppt.c

## Purpose
This file implements the SMU 13.0.7 powerplay table backend for AMD dGPU power management. It binds ASIC-specific message, clock, feature, table, power-source, and workload mappings into `struct smu_context`, then supplies the `pptable_funcs` callbacks used by the common SWSMU framework for firmware table setup, DPM clock control, overdrive, sensors, GPU metrics, thermal policy, power limits, reset, BACO, GFXOFF, WBRF, and interrupt work.

## Important APIs and Data Structures
- `smu_v13_0_7_set_ppt_funcs(struct smu_context *smu)` is the exported entry point. It installs `smu_v13_0_7_ppt_funcs`, mapping arrays, `SMU13_0_7_DRIVER_IF_VERSION`, and SMU message-control registers.
- `smu_v13_0_7_ppt_funcs` is the integration contract with the common SMU core. It combines local callbacks with generic SMU 13 helpers such as `smu_v13_0_init_microcode`, `smu_v13_0_set_power_limit`, `smu_v13_0_register_irq_handler`, and `smu_cmn_*`.
- Mapping tables include `smu_v13_0_7_message_map`, `smu_v13_0_7_clk_map`, `smu_v13_0_7_feature_mask_map`, `smu_v13_0_7_table_map`, `smu_v13_0_7_pwr_src_map`, and `smu_v13_0_7_workload_map`.
- Firmware data structures are ASIC-specific: `PPTable_t`, `SkuTable_t`, `SmuMetricsExternal_t`, `OverDriveTableExternal_t`, `DpmActivityMonitorCoeffIntExternal_t`, and `WifiBandEntryTable_t`.
- DPM state is stored in `struct smu_13_0_dpm_context`, especially per-clock `struct smu_dpm_table` instances and PCIe link information.

## Control Flow
Initialization starts when the higher-level SMU selection code calls `smu_v13_0_7_set_ppt_funcs`. Runtime setup then follows the function table: initialize microcode, fetch and validate the powerplay table, initialize SMU tables, set driver table locations, write the PPTABLE, enable allowed features, and populate DPM and UMD pstate state.

`smu_v13_0_7_setup_pptable` chooses the source powerplay table, with paths for VBIOS, PMFW combo PPTABLE, and appended DPM information. `smu_v13_0_7_tables_init` sizes VRAM-backed SMU tables and CPU caches, while `smu_v13_0_7_allocate_dpm_context` prepares local DPM bookkeeping. `smu_v13_0_7_set_default_dpm_table` queries SMU DPM levels when features are enabled and falls back to VBIOS boot clocks when they are not.

Runtime callbacks translate driver requests into SMU messages. Sensor reads use `smu_v13_0_7_get_smu_metrics_data`; sysfs clock output uses `emit_clk_levels`; forced levels and performance profiles compute min/max clock ranges; overdrive editing validates feature support and updates `SMU_TABLE_OVERDRIVE`; custom power profiles update `SMU_TABLE_ACTIVITY_MONITOR_COEFF`; and power-limit changes either use the standard PPT limit path or overdrive PPT when user overdrive permits limits above the firmware message limit.

## Dependencies
The file depends on common AMDGPU and SWSMU headers plus SMU 13.0.7 firmware contracts: `smu_v13_0.h`, `smu13_driver_if_v13_0_7.h`, `smu_v13_0_7_pptable.h`, and `smu_v13_0_7_ppsmc.h`. It also depends on MP1 and NBIO register definitions, ATOM firmware/VBIOS parsing helpers, `smu_cmn` table/message helpers, and RAS support.

## Integration Points
- `smu_context` receives all public integration state: `ppt_funcs`, maps, driver interface version, and message-control register layout.
- Common SMU code calls the installed callbacks for sysfs, hwmon, runtime PM, reset, feature masks, and power profile operations.
- Firmware communication goes through `smu_cmn_send_smc_msg*`, `smu_cmn_update_table`, `smu_cmn_get_metrics_table`, and generic SMU 13 routines.
- User-visible surfaces include pp_dpm clock levels, overdrive controls, power profile controls, fan speed readings, GPU metrics, thermal alerts, and power cap handling.

## Risks
- Many code paths depend on firmware table layout and driver interface version matching exactly; stale `smu13_driver_if_v13_0_7.h` or PMFW changes can corrupt table interpretation.
- Overdrive and power-limit handling mutates cached user, boot, and active overdrive tables; partial upload failures can leave driver state different from firmware state.
- DPM fallback to boot clocks hides disabled features but may misrepresent capabilities if boot values are absent or in unexpected units.
- PCIe override packing uses bit fields for level, generation, and lane count; incorrect caps can underclock links or request unsupported link settings.
- Mode1 reset intentionally marks `adev->no_hw_access` and sleeps after a debug mailbox command, so ordering and reset support checks are critical, especially outside SR-IOV.

## Test and Build Signals
- Build coverage comes from compiling the AMDGPU SWSMU driver with SMU 13 support; this file is expected to compile with its generated firmware interface headers and register headers.
- Useful runtime signals are successful SMU firmware version checks, `is_dpm_running` returning true for the DPM feature mask, readable GPU metrics, valid pp_dpm sysfs output, and successful power/clock limit changes.
- Regression-sensitive areas need hardware or simulator validation: overdrive edits, custom workload profiles, power-limit changes above default, PCIe parameter overrides, mode1 reset, fan readings, BACO, GFXOFF, and WBRF exclusion-range support.
