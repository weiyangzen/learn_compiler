# Research: sources/linux/drivers/gpu/drm/amd/pm/swsmu/smu11/navi10_ppt.c

## Purpose

This file provides the SMU11 powerplay table implementation for Navi10-family ASICs handled through the AMDGPU SWSMU layer: Navi10, Navi12, and Navi14. It binds generic SMU/power-management operations to ASIC-specific firmware messages, clocks, features, tables, metrics formats, OverDrive controls, display watermarks, BACO/runtime power behavior, I2C transactions, and board-specific workarounds.

## Important APIs/Data Structures

- `navi10_set_ppt_funcs()` is the exported entry point. It installs `navi10_ppt_funcs`, clock/feature/table/power/workload maps, selects the SMU driver interface version by MP1 IP version, and initializes the message map.
- `navi10_ppt_funcs` is the `struct pptable_funcs` vtable used by the common SMU layer. It wires Navi-specific helpers into lifecycle, DPM, display, sensor, OverDrive, metrics, I2C, BACO, and config-table operations.
- `navi10_message_map`, `navi10_clk_map`, `navi10_feature_mask_map`, `navi10_table_map`, `navi10_pwr_src_map`, and `navi10_workload_map` translate common SMU enums to PPSMC firmware ABI IDs.
- `PPTable_t`, `Watermarks_t`, `OverDriveTable_t`, `SmuMetrics_*`, `SwI2cRequest_t`, `DpmActivityMonitorCoeffInt_t`, and `DriverSmuConfig_t` are firmware-facing table layouts imported from the SMU11 driver interface headers.
- `navi1x_throttler_map` maps firmware throttler bits to common GPU metrics throttler bits.

## Control Flow

Initialization starts when `navi10_set_ppt_funcs()` installs maps and the function table. The common SMU code then calls `setup_pptable`, which runs `smu_v11_0_setup_pptable()`, copies the VBIOS powerplay `smc_pptable` into the driver table, appends AtomBIOS `smc_dpm_info` fields, applies GFXOFF-related debug overrides, and records platform capabilities such as GPIO-controlled DC, BACO/MACO support, thermal controller type, and OverDrive limits.

SMC table initialization allocates VRAM-backed SMU tables plus CPU-side mirrors for metrics, watermarks, driver config, and GPU metrics cache, then allocates a `smu_11_0_dpm_context`. DPM setup queries firmware for enabled clock domains where available, otherwise seeds single boot-value levels. Fine-grained DPM is inferred from `DpmDescriptor[clk].SnapToDiscrete`.

Runtime operations mostly route through `navi10_ppt_funcs`. Clock level display and forcing use the DPM context plus `smu_v11_0_get_dpm_freq_by_index()` and soft limit messages. Display update paths send display-count, hard UCLK, DCEFCLK, and watermark-table requests. Sensor and GPU metrics paths read PMFW metrics tables and normalize units for sysfs and `gpu_metrics_v1_3`.

OverDrive flow fetches the boot OD table from SMU, fills missing Navi10 voltage-curve points by querying base voltage, validates user changes against VBIOS OD ranges, and commits changed OD tables through `SMU_TABLE_OVERDRIVE`. I2C flow registers SMU-backed adapters and translates Linux `i2c_msg` arrays into `SwI2cRequest_t`, sent via `SMU_TABLE_I2C_COMMANDS`.

## Dependencies

The file depends on AMDGPU core structures, PCI and I2C kernel APIs, AtomBIOS table access, SMU common helpers (`smu_cmn_*`), SMU v11 common helpers (`smu_v11_0_*`), Navi10 SMU firmware ABI headers, NBIO/THM/MP register definitions, and the UMC CDR workaround table data. It assumes firmware table layouts and PPSMC message IDs match the selected `smc_driver_if_version`.

## Integration Points

- The SWSMU core calls the installed `pptable_funcs` for driver initialization, suspend/resume, sysfs power controls, sensors, display clock coordination, and metrics export.
- AtomBIOS provides powerplay and `smc_dpm_info` data that become the driver PPTABLE sent to PMFW.
- Display code supplies watermark ranges and minimum display/memory clock requirements through SMU callbacks.
- HWMON/RAS/FRU paths can use the registered SMU I2C adapters.
- Runtime power management and audio-function state interact with BACO enter/exit sequencing.
- Navi10/Navi14 UMC CDR workarounds integrate SMU messages, dummy pstate table placement, and UCLK hard-limit toggling after SMU init.

## Risks

This is firmware ABI-sensitive code: message IDs, table IDs, structure sizes, and metrics layout selection must match the loaded PMFW. Several branches depend on exact MP1 IP versions, firmware version thresholds, PCI IDs, and board revisions, so adding a new Navi-family SKU without updating these paths can select the wrong metrics format or table size. OverDrive validation protects against VBIOS range violations, but incorrect unit scaling, voltage scaling, or suspend/resume preservation could still misprogram user clocks. Display watermarks are loaded only once after `WATERMARKS_EXIST`, so stale watermark state can matter. I2C command construction is bounded by adapter quirks, but failures propagate from PMFW table transfers rather than direct bus hardware status.

## Test/Build Signals

Build coverage should compile this file with the Navi10 SMU11 headers and all referenced `pptable_funcs` members. Runtime signals include successful SMU driver interface version checks for MP1 11.0.0, 11.0.5, and 11.0.9; successful PPTABLE and WATERMARKS transfers; populated DPM tables in sysfs; valid `gpu_metrics_v1_3` output across legacy and newer firmware thresholds; working fan/sensor reads; and successful registration of SMU I2C buses. Workaround-specific signals include absence of UMC CDR errors on affected Navi10/Navi14 firmware and no BACO resume hangs in runpm/audio-function scenarios.
