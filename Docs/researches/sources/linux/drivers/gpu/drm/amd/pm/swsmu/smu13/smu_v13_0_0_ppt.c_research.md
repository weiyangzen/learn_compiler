# Research: sources/linux/drivers/gpu/drm/amd/pm/swsmu/smu13/smu_v13_0_0_ppt.c

## Purpose
This file implements the SMU13.0.0-family PPT backend, covering Navi 31/related desktop dGPU variants including IP 13.0.0 and 13.0.10 behavior. It maps generic SMU messages/features/tables/workloads to PPSMC constants, retrieves and validates PMFW/VBIOS power tables, initializes chip-specific SMU tables, implements metrics, clock/DPM, overdrive, fan, power, I2C, reset, ECC/RAS, PCIe, WBRF, and finally registers all callbacks through `smu_v13_0_0_set_ppt_funcs()`.

## Important APIs/Data Structures
- Mapping tables: `smu_v13_0_0_message_map`, `smu_v13_0_0_clk_map`, `smu_v13_0_0_feature_mask_map`, `smu_v13_0_0_table_map`, `smu_v13_0_0_pwr_src_map`, `smu_v13_0_0_workload_map`, and `smu_v13_0_0_throttler_map`.
- PPT/table setup: `smu_v13_0_0_setup_pptable`, `smu_v13_0_0_get_pptable_from_pmfw`, `smu_v13_0_0_store_powerplay_table`, `smu_v13_0_0_append_powerplay_table`, `smu_v13_0_0_check_powerplay_table`, `smu_v13_0_0_tables_init`, `smu_v13_0_0_init_smc_tables`.
- DPM and clocks: `smu_v13_0_0_set_default_dpm_table`, `smu_v13_0_0_get_dpm_ultimate_freq`, `smu_v13_0_0_emit_clk_levels`, `smu_v13_0_0_force_clk_levels`, and shared helpers from `smu_v13_0.c`.
- Metrics/sensors: `smu_v13_0_0_get_smu_metrics_data`, `smu_v13_0_0_read_sensor`, `smu_v13_0_0_get_current_clk_freq_by_table`, `smu_v13_0_0_get_gpu_metrics`.
- Overdrive: feature constants, `smu_v13_0_0_get_od_setting_limits`, `smu_v13_0_0_set_default_od_settings`, `smu_v13_0_0_restore_user_od_settings`, `smu_v13_0_0_od_edit_dpm_table`, and upload/fetch helpers for `OverDriveTableExternal_t`.
- Platform controls: I2C algorithm/quirks/init/fini, Mode1/Mode2 reset, MP1 unload, DF C-state, GFX feature enable, ECC table access, WBRF support, and PCIe parameter update.
- Registration: `smu_v13_0_0_ppt_funcs` and `smu_v13_0_0_set_ppt_funcs`.

## Control Flow
Registration assigns callback tables, all common-to-ASIC maps, driver interface version, and debug mailbox registers. It also disables GFXOFF on displayless 13.0.10 devices. During initialization, table sizes are declared with `SMU_TABLE_INIT`, metrics/watermark/ECC/OD buffers are allocated, a DPM context is allocated, and common `smu_v13_0_init_smc_tables` allocates shared driver/OD/combo buffers.

PPTABLE setup fetches a PMFW combo PPTABLE into `combo_pptable`, copies the embedded `PPTable_t` into `driver_pptable`, optionally appends the ATOM `BoardTable_t` when SCPM is not handling it, then derives capabilities such as DC GPIO control, BACO/MACO support, OD availability, thermal controller type, OD settings pointer, and no-fan state.

Clock setup populates SOC, GFX, UCLK, FCLK, VCLK, DCLK, and DCEF DPM tables from firmware if the feature is enabled, otherwise from VBIOS boot values. GFX max can be clamped to driver-reported game clock. Metrics paths refresh the SMU metrics table and translate PMFW fields into generic sensors or `gpu_metrics_v1_3`.

Overdrive control validates each requested setting against PPTABLE min/max limits, updates the cached OD table, sets `FeatureCtrlMask` for the current operation, uploads changed portions to PMFW, and maintains a separate user OD cache for suspend/resume restoration. Power limit setting uses normal `SetPptLimit` up to the PMFW message limit and OD PPT percentage above that when OD is enabled.

## Dependencies
- Chip PMFW and interface headers: `smu13_driver_if_v13_0_0.h`, `smu_v13_0_0_pptable.h`, `smu_v13_0_0_ppsmc.h`.
- Shared SMU13/common helpers: `smu_v13_0.h`, `smu_cmn_*`, shared DPM, firmware, fan, reset, BACO, WBRF, and PCIe helpers from `smu_v13_0.c`.
- AMDGPU core subsystems: ATOM BIOS, RAS, I2C, PCI, PM mutexes, VCN/JPEG instance data, device display capabilities, and SR-IOV checks.
- Generated MP/NBIO register headers for mailbox and PCIe behavior.

## Integration Points
- The `pptable_funcs` table is the main integration contract with common SMU code.
- Sysfs/hwmon consumers reach clocks, OD, sensors, fan speed, power limits, power profiles, and GPU metrics through these callbacks.
- Display and media blocks integrate through DPM tables, VCN/JPEG power messages, watermarks, and max clock reporting.
- RAS integrates through ECC table support checks, bad-page count/channel messages, Mode1 reset fatal-error parameters, and RAS-triggered sysfs gating.
- Board management integrates through SMU I2C adapters assigned to FRU and RAS EEPROM buses.
- Wireless coexistence uses WBRF version gating and shared UCLK shadow/exclusion table callbacks.

## Risks
- Firmware-version gates are behaviorally significant, especially for GFXOFF, energy accumulator validity, compute-profile optimization, Mode1 RAS parameters, ECC table support, and WBRF.
- OD updates depend on `FeatureCtrlMask` as an operation selector rather than persistent state; caching mistakes can lose or over-apply user settings.
- The I2C path builds PMFW command arrays from Linux I2C messages; message length and direction changes must respect PMFW command limits and adapter quirks.
- Power-limit logic mixes direct PPT limits and OD percentage limits; inconsistent `current_power_limit` or message-limit values can produce confusing bounds.
- Metrics field units vary: some fields are percentages, some need `<< 8`, some are MHz, and some firmware versions invert availability semantics.
- PCIe table construction from `SkuTable` must filter empty link levels and cap capabilities without corrupting local reporting.

## Test/Build Signals
- Build signal: successful compilation requires all PMFW-generated structures, PPSMC message IDs, feature bits, and OD fields to match this implementation.
- Initialization signal: PMFW combo PPTABLE fetch, table allocation, BoardTable append, and powerplay validation complete without errors.
- Runtime signals: `pp_dpm_*`, OD sysfs, GPU metrics v1.3, fan PWM/RPM, I2C adapters, power profiles, power limits, ECC info, and PCIe level reporting work on supported IPs.
- Reset/RAS signals: Mode1/Mode2 reset paths return expected support codes, fatal RAS reset parameters are sent on supported firmware, and ECC table reads work only on supported 13.0.10 firmware.
- Negative signals: `-ENOTSUPP` on expected OD features, failed `SMU_TABLE_OVERDRIVE` uploads, invalid firmware gates, or RAS-triggered `unavailable` clock output identify runtime constraints rather than generic failure.
