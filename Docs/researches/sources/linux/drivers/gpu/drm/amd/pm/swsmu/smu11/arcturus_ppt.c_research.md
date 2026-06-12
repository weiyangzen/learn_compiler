# Research: sources/linux/drivers/gpu/drm/amd/pm/swsmu/smu11/arcturus_ppt.c

## Purpose
This file implements the Arcturus SMU11 board-specific PowerPlay table functions. It maps common SMU messages/features/clocks to Arcturus firmware IDs, initializes firmware tables and DPM context, sets up the PowerPlay table, exposes clocks/sensors/fan/power/profile controls, handles I2C-over-SMU, logs throttling, and installs the Arcturus `pptable_funcs`.

## Important APIs/Data Structures
- Mapping tables: `arcturus_message_map`, `arcturus_clk_map`, `arcturus_feature_mask_map`, `arcturus_table_map`, `arcturus_pwr_src_map`, and `arcturus_workload_map`.
- Feature and throttling data: `arcturus_dpm_features` and `arcturus_throttler_map`.
- Table/DPM setup helpers: `arcturus_tables_init`, `arcturus_allocate_dpm_context`, `arcturus_init_smc_tables`, `arcturus_setup_pptable`, and `arcturus_set_default_dpm_table`.
- Runtime controls: sensor/metrics readers, `arcturus_emit_clk_levels`, `arcturus_force_clk_levels`, fan setters/getters, power limit/profile functions, VCN enable, DF C-state, and PLPD policy selection.
- I2C integration: `arcturus_i2c_xfer`, `arcturus_i2c_algo`, adapter quirks, init, and fini.
- Export: `arcturus_set_ppt_funcs`.

## Control Flow
Initialization installs maps and `pptable_funcs`, allocates SMU tables for PPT, metrics, I2C commands, PM status log, and activity-monitor coefficients, then allocates SMU11 DPM context and XGMI PLPD policy. PPT setup calls common SMU11 setup, copies the embedded `PPTable_t`, appends ATOM SMC DPM info, and checks BACO/fan capabilities. Runtime sysfs and driver callbacks query cached or transferred metrics, emit DPM levels, send mailbox commands to adjust soft limits or power profiles, and forward I2C transactions through the SMU table interface.

## Dependencies
- Includes AMDGPU, ATOM firmware/BIOS, SMU common, Arcturus PMFW/PPSMC, SMU11 common, NBIO/THM register headers, XGMI, RAS, I2C, and PCI headers.
- Depends on `smu_v11_0.h`, `smu_v11_0_pptable.h`, `smu11_driver_if_arcturus.h`, and `arcturus_ppt.h`.
- Uses common helpers such as `smu_cmn_send_smc_msg*`, `smu_cmn_get_metrics_table`, `smu_v11_0_set_single_dpm_table`, and `smu_driver_table_init`.

## Integration Points
- Built by the SMU11 Makefile and selected by Arcturus device initialization.
- Integrates with sysfs DPM/OD interfaces through `pptable_funcs`.
- Integrates with AMDGPU RAS by suppressing clock output during RAS interrupts.
- I2C adapter registration exposes PMFW-mediated I2C transactions to kernel I2C clients.
- Thermal throttling logging maps firmware throttler bits to SMU logging labels.

## Risks
- Firmware version gates exist for XGMI PLPD and clock forcing; unsupported firmware can return errors or disable policy.
- Many operations depend on valid PowerPlay and SMC DPM table layouts; mismatched VBIOS data can corrupt DPM/fan/power behavior.
- I2C command packing must match PMFW expectations for flags, speed, address, and payload lengths.
- Runtime metrics units are converted in several paths, so unit mistakes can affect sysfs and `gpu_metrics`.

## Test/Build Signals
- Build signals include successful compilation with the Arcturus PMFW interface and linking against SMU11 common helpers.
- Runtime validation points include PPT setup logs, BTC command success, DPM table population, fan read/write behavior, I2C adapter registration, and `gpu_metrics` population.
