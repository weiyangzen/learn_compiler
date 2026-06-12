# Research: sources/linux/drivers/gpu/drm/amd/pm/powerplay/smumgr/iceland_smumgr.c

## Purpose

This file implements the Iceland-specific PowerPlay SMU manager for AMDGPU SMU7/SMU71-era hardware. It handles SMC firmware upload/start, firmware-header parsing, SMC DPM table construction, voltage and PM fuse population, graphics and memory DPM levels, fan-table programming, memory timing tables, memory-controller register tables, and low-SCLK/OD update support.

The file exposes its behavior through `const struct pp_smumgr_func iceland_smu_funcs`.

## Important APIs/Data Structures

- `iceland_smu_funcs`: callback table consumed by the common PowerPlay hardware manager. It provides SMU lifecycle, message, table-population, thermal, firmware-header, offset, macro-definition, MC-register, and DPM-running callbacks.
- `struct iceland_smumgr`: private backend stored in `hwmgr->smu_backend`; includes common `smu7_smumgr`, `SMU71_Discrete_DpmTable`, PM fuses, ULV settings, SMC-format MC registers, and a driver-side MC register table.
- PowerTune defaults:
  - `defaults_iceland`
  - `defaults_icelandxt`
  - `defaults_icelandpro`
  These are selected by PCI device ID in `iceland_initialize_power_tune_defaults`.
- Firmware upload helpers:
  - `iceland_upload_smc_firmware_data`
  - `iceland_smu_upload_firmware_image`
  - `iceland_smu_start_smc`
- Table population helpers for voltage, PM fuses, ULV, PCIe link, graphics, memory, ACPI, BAPM, SVI2, memory timing, and MC register tables.

## Control Flow

Initialization begins with `iceland_smu_init`, which allocates `struct iceland_smumgr`, stores it in `hwmgr->smu_backend`, and invokes common `smu7_init`.

SMU startup is performed by `iceland_start_smu`. If SMC RAM is not running, it uploads firmware using `iceland_smu_upload_firmware_image`, then calls `iceland_smu_start_smc` to program the jump-on-start address, enable the SMC clock, release reset, and wait for firmware interrupts. It then reads the `SoftRegisters` offset from the SMU71 firmware header and requests firmware loading through `smu7_request_smu_load_fw`.

Firmware image upload retrieves SMC firmware via `cgs_get_firmware_info`, checks 4-byte alignment and the `ICELAND_SMC_SIZE` limit, waits for SMC boot, toggles SMC misc/control bits, stops the clock, resets the SMC, and writes firmware words through indirect SMC index/data registers with auto-increment enabled.

`iceland_init_smc_table` is the central table builder. It selects PowerTune defaults, clears the staged DPM table, populates voltage tables, system flags, ULV settings, link levels, graphics levels, memory levels, ACPI level, placeholder UVD/VCE/ACP levels, memory timing parameters, boot levels, initial state, BAPM/thermal fields, and SVI2 configuration. It converts fields to SMC endianness, uploads the DPM table body, uploads ULV settings, initializes/uploads the MC register table, and uploads PM fuses.

Graphics levels are built by `iceland_populate_all_graphic_levels`. For each SCLK DPM level, `iceland_populate_single_graphic_level` calculates SCLK PLL/spread-spectrum fields, resolves VDDC from dependency tables, optionally applies phase shedding, sets activity/hysteresis/watermark/deep-sleep fields, converts to SMC format, and later maps graphics levels to low/mid/high PCIe DPM levels before uploading the full graphics-level array.

Memory levels are built by `iceland_populate_all_memory_levels`. `iceland_populate_single_memory_level` resolves VDDC and VDDCI, applies phase shedding, configures GDDR5 strobe/EDC flags or DDR3 frequency ratios, reads DLL state from MC registers, calculates MPLL fields through AtomBIOS, converts the level to SMC format, and uploads the memory-level array.

Memory-controller register initialization starts in `iceland_initialize_mc_reg_table`: it mirrors live MC registers to LP registers, fetches a VBIOS MC register table for the memory module, copies it to `iceland_mc_reg_table`, derives S0 register addresses, adds special PMG/MRS-derived registers, marks only values that vary across entries as valid, and later uploads an SMC-format `SMU71_Discrete_MCRegisters` table.

Runtime updates include `iceland_update_sclk_threshold`, which can upload `LowSclkInterruptThreshold`, refresh MC register table data when MCLK OD changes, and reprogram memory timings when SCLK/MCLK OD changes.

## Dependencies

- Common SMU7 helpers: `smu7_init`, `smu7_smu_fini`, `smu7_is_smc_ram_running`, `smu7_program_jump_on_start`, `smu7_request_smu_load_fw`, `smu7_check_fw_load_finish`, SMC SRAM copy/read helpers, and SMU message helpers.
- CGS firmware and register interfaces: `cgs_get_firmware_info`, `cgs_read_register`, `cgs_write_register`, `cgs_read_ind_register`, `cgs_write_ind_register`.
- AtomBIOS and PP table helpers: PLL divider queries, memory clock spread spectrum, DRAM timing programming, MC register table initialization, response times, boot-level lookup, voltage conversion, PCIe lane encoding, and phase-shedding inputs.
- Hardware manager state from `struct pp_hwmgr`, `struct smu7_hwmgr`, `hwmgr->dyn_state`, display configuration, thermal controller, and platform capability flags.
- SMU71 firmware layout and register definitions from `smu71_discrete.h`, SMU/GMC/BIF/DCE register headers, and PowerPlay SMC message headers.

## Integration Points

- The common PowerPlay layer dispatches Iceland operations through `iceland_smu_funcs`.
- `hwmgr->smu_backend` is the owned `struct iceland_smumgr`; `hwmgr->backend` is the shared `struct smu7_hwmgr`.
- Firmware-header offsets populate `dpm_table_start`, `soft_regs_start`, `mc_reg_table_start`, `fan_table_start`, `arb_table_start`, and `ulv_setting_starts`, which later table uploads depend on.
- Voltage table population integrates `smu7_hwmgr` voltage tables, `hwmgr->dyn_state` dependency/leakage tables, GPIO/SVID2 control mode, and SMC `SMU71_Discrete_VoltageLevel` entries.
- MC register table support integrates AtomBIOS VRAM info, live MC registers, low-power register aliases, DPM MCLK levels, and SMC SRAM MC register table layout.
- Fan setup integrates thermal controller fan parameters, `CG_FDO_CTRL1`, `CG_MULT_THERMAL_CTRL`, the SMC fan table offset, and common microcode fan-control platform capability.

## Risks

- `iceland_populate_smc_mvdd_table` sets `MvddLevelCount` from the MVDD table but loops using `table->VddciLevelCount`, which is suspicious if VDDCI and MVDD table sizes differ.
- `iceland_populate_smc_voltage_table` converts `StdVoltageHiSidd` twice and does not convert `StdVoltageLoSidd`, which may be a latent endian bug.
- Firmware upload writes raw image data only after alignment and size checks; any incorrect `ucode_start_address` or firmware info can write an invalid SMC image.
- Many table builders assume dependency tables and counts are present and coherent. Assertions catch some cases, but invalid PPTable data can still reach direct array indexing or arithmetic.
- MC register-table derivation is sensitive to VBIOS table bounds, memory type, module index, and special-register expansion. A bad valid flag or register alias mapping would upload incorrect MC data.
- Placeholder UVD/VCE/ACP population functions return success without filling tables, so callers must not assume Iceland has full multimedia DPM table support here.

## Test/Build Signals

- Build coverage should compile this file with Iceland/SMU71 PowerPlay support and catch structure, callback, and register macro drift.
- Firmware startup validation should cover aligned and oversized firmware images, successful SMC reset/clock/start sequencing, and `SoftRegisters` discovery.
- Table validation should exercise XT/PRO/default device IDs, SVID2/GPIO/static voltage-control combinations, EVV leakage tables, phase shedding enabled/disabled, GDDR5 and DDR3 memory paths, and OD updates for SCLK/MCLK.
- Runtime smoke signals include successful `iceland_init_smc_table`, valid MC register table upload, successful fan-table upload when microcode fan control is enabled, `iceland_is_dpm_running` returning true after DPM starts, and no assertion from low-SCLK or memory-timing update paths.
