# Research: sources/linux/drivers/gpu/drm/amd/pm/powerplay/hwmgr/vega12_processpptables.c

## Purpose
`vega12_processpptables.c` implements the Vega12 PowerPlay table parser. It obtains the AtomBIOS or soft PowerPlay table, validates it, translates Vega12 platform capability bits into generic PowerPlay capabilities, copies overdrive and power-saving limits into `phm_ppt_v3_information`, duplicates the embedded SMU PPTable, and enriches that table with additional VBIOS SMU DPM fields.

## Important APIs/data structures
- `vega12_pptable_funcs` exports `.pptable_init = vega12_pp_tables_initialize` and `.pptable_fini = vega12_pp_tables_uninitialize`.
- `get_powerplay_table()` loads `powerplayinfo` through `smu_atom_get_data_table()` unless `hwmgr->soft_pp_table` is already set, then caches the table pointer and size.
- `check_powerplay_tables()` rejects unsupported revisions and zero-sized structures.
- `set_platform_caps()` maps `ATOM_VEGA12_PP_PLATFORM_CAP_*` bits into `PHM_PlatformCaps_*`.
- `init_powerplay_table_information()` fills `struct phm_ppt_v3_information` thermal controller type, OD limits, power limits, software shutdown temperature, clock-limit arrays, and duplicated `PPTable_t`.
- `append_vbios_pptable()` copies `struct pp_atomfwctrl_smc_dpm_parameters` fields into the duplicated SMU `PPTable_t`.

## Control flow
- `vega12_pp_tables_initialize()` allocates `hwmgr->pptable`, retrieves the PowerPlay table, validates it, sets platform caps, then initializes parsed table information.
- `init_powerplay_table_information()` sets thermal support, microcode fan control, clamps engine overdrive hard max to `VEGA12_ENGINECLOCK_HARDMAX`, copies OD and clock arrays through common PHM helpers, duplicates `powerplay_table->smcPPTable`, and calls `append_vbios_pptable()`.
- `append_vbios_pptable()` queries Atom firmware for SMU DPM information and copies I2C, sensor, VR mapping, current/offset telemetry, GPIO, LED, spread-spectrum, and VR2 address fields into the SMU PPTable.
- `vega12_pp_tables_uninitialize()` frees all dynamically allocated arrays and the duplicated `smc_pptable`, then frees `hwmgr->pptable`.
- A legacy state-entry parser is present under `#if 0` and is not compiled.

## Dependencies
- Depends on `vega12_pptable.h` for `ATOM_Vega12_POWERPLAYTABLE`, capability bits, OD indexes, and clock indexes.
- Depends on `vega12/smu9_driver_if.h` for `PPTable_t`.
- Depends on Atom firmware helpers from `ppatomfwctrl.h`, `atomfirmware.h`, and `smu_atom_get_data_table()`.
- Uses common PowerPlay helpers and macros such as `phm_cap_set()`, `phm_cap_unset()`, `phm_copy_overdrive_settings_limits_array()`, `phm_copy_clock_limits_array()`, `PP_ASSERT_WITH_CODE()`, and endian conversion helpers.
- Uses kernel allocation helpers `kzalloc_obj()`, `kmemdup()`, and `kfree()`.

## Integration points
- `vega12_hwmgr_init()` installs `vega12_pptable_funcs` so generic PowerPlay initialization can call this parser.
- `vega12_hwmgr.c` later reads `hwmgr->pptable` as `struct phm_ppt_v3_information`, copies `smc_pptable` into backend SMU state, and uses thermal/power/OD limits from the parsed table.
- Atom firmware/VBIOS is the authoritative source for the table and the additional SMU DPM fields appended after duplication.

## Risks
- On initialization failure after allocating `hwmgr->pptable` or duplicated subfields, the function returns immediately and does not unwind partial allocations locally.
- `append_vbios_pptable()` assigns `Vr2_I2C_address` twice, which is harmless but suggests possible copy/paste drift from the firmware parameter structure.
- The parser assumes the BIOS table layout matches `ATOM_Vega12_POWERPLAYTABLE`; invalid offsets or malformed firmware contents are only lightly checked.
- Engine clock OD hard max is clamped to a local constant, which may diverge from firmware or product-specific limits.
- The soft PowerPlay table path caches the pointer without copying, so its lifetime must outlive parser and SMU table initialization.

## Test/build signals
- Build validation should confirm `struct phm_ppt_v3_information`, Atom firmware DPM parameters, and `PPTable_t` field names match the code.
- Runtime success is visible when `vega12_pp_tables_initialize()` returns zero and `vega12_init_smc_table()` can upload the duplicated and appended `smc_pptable`.
- Negative validation should include missing PowerPlay table, unsupported revision, invalid structure size, failed Atom firmware DPM query, and allocation failure paths.
