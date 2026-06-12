# Research: sources/linux/drivers/gpu/drm/amd/pm/powerplay/hwmgr/vega20_processpptables.c

## Purpose
This file initializes and tears down Vega20 PowerPlay table data. It locates the VBIOS PowerPlay table, validates table revision and SMU PPTable version, maps VBIOS platform caps to PowerPlay platform caps, copies OD and power-saving clock limits, clones the embedded SMU PPTable, augments it with additional VBIOS SMC DPM data, and publishes the result through `vega20_pptable_funcs`.

## Important APIs/Data Structures
- `vega20_pptable_funcs` exposes `.pptable_init` and `.pptable_fini` callbacks.
- `ATOM_Vega20_POWERPLAYTABLE` from `vega20_pptable.h` is the input schema.
- `struct phm_ppt_v3_information` is allocated as `hwmgr->pptable` and stores parsed OD arrays, power-saving clock arrays, shutdown temperature, power limits, and `smc_pptable`.
- `PPTable_t` is copied from VBIOS and later uploaded to the SMU.
- `struct atom_smc_dpm_info_v4_4` supplies telemetry, VR mapping, GPIO, spread-spectrum, and I2C controller fields appended into the SMU PPTable.

## Control Flow
`vega20_pp_tables_initialize()` allocates `hwmgr->pptable`, fetches the powerplay table from `hwmgr->soft_pp_table` or AtomBIOS, validates it, maps platform capabilities, and calls `init_powerplay_table_information()`. That function records thermal and fan limits, copies OD feature/settings arrays when revision 1 is present, copies power-saving clocks, duplicates the embedded SMU PPTable, appends SMC DPM information, and overrides the fan target temperature to 105. `vega20_pp_tables_uninitialize()` frees all arrays, the copied SMU PPTable, and `hwmgr->pptable`.

## Dependencies
The file depends on AtomBIOS table access (`smu_atom_get_data_table()` and `GetIndexIntoMasterDataTable()`), SMU11 table definitions, `vega20_pptable.h`, PowerPlay cap helpers from `hardwaremanager.h`, memory allocation helpers, endian conversion helpers, and shared PPT helper routines such as `phm_copy_overdrive_settings_limits_array()` and `phm_copy_clock_limits_array()`.

## Integration Points
`vega20_hwmgr_init()` assigns `hwmgr->pptable_func = &vega20_pptable_funcs`, so generic PowerPlay setup invokes this code before hwmgr DPM enablement. The parsed `hwmgr->pptable` data drives platform caps, OD8 capability initialization, thermal ranges, power limits, and SMU PPTable upload in `vega20_hwmgr.c`.

## Risks
- Early returns after partial allocation can leak until higher-level teardown runs, depending on caller behavior.
- VBIOS table revisions, counts, and SMU `PPTABLE_V20_SMU_VERSION` must match driver expectations.
- The code force-overrides `FanTargetTemperature`, which can mask VBIOS-provided policy.
- The OD feature copy uses byte-sized destination entries from VBIOS arrays; index alignment with hwmgr OD8 settings is critical.
- Missing `smc_dpm_info` data aborts PPTable initialization.

## Test/Build Signals
Build signals include matching AtomBIOS and SMU table type definitions. Runtime signals include successful PPT init, no "Unsupported PPTable format" or version mismatch messages, populated OD and power-saving arrays, correct platform cap flags, and successful later upload of the copied `PPTable_t`.
