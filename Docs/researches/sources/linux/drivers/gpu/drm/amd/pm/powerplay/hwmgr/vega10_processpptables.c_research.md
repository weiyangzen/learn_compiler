# Research: sources/linux/drivers/gpu/drm/amd/pm/powerplay/hwmgr/vega10_processpptables.c

## Purpose

`vega10_processpptables.c` loads, validates, translates, and frees Vega10 PowerPlay table data. It reads the packed `ATOM_Vega10_POWERPLAYTABLE` from `hwmgr->soft_pp_table` or Atom firmware, converts its subtables into runtime `phm_ppt_v2_information` allocations, initializes thermal/fan and overdrive platform descriptors, exposes the Vega10 `pp_table_func`, and provides helpers to enumerate and decode BIOS power states.

## Important APIs and Data Structures

The exported API surface is `vega10_pptable_funcs`, `vega10_get_number_of_powerplay_table_entries()`, `vega10_get_powerplay_table_entry()`, and `vega10_baco_set_cap()`.

The main private flow uses `get_powerplay_table()`, `check_powerplay_tables()`, `set_platform_caps()`, `init_thermal_controller()`, `init_over_drive_limits()`, `init_powerplay_extended_tables()`, `init_dpm_2_parameters()`, `vega10_pp_tables_initialize()`, and `vega10_pp_tables_uninitialize()`.

Important conversion helpers allocate runtime tables for MM clocks, SOC/GFX/MCLK/DCEF/PIX/PHY/DISP clocks, PCIe levels, hard limits, voltage lookup tables, valid clock arrays, and the TDP/power-tune table. `get_scl_sda_value()` maps compact Vega10 I2C line IDs into SCL/SDA pin IDs for newer PowerTune table revisions.

The key runtime destination is `struct phm_ppt_v2_information`, stored at `hwmgr->pptable`.

## Control Flow

Initialization starts in `vega10_pp_tables_initialize()`. It allocates `hwmgr->pptable`, fetches the firmware PowerPlay table, validates revision, table size, state table offset, and state count, then sets platform caps from `ulPlatformCaps`.

Thermal initialization copies thermal-controller type, I2C metadata, fan presence, tachometer pulses, and RPM range. If a fan table is present, it branches by fan-table revision and fills advanced fan-control parameters, enabling `PHM_PlatformCaps_MicrocodeFanControl`.

Extended table initialization computes subtable pointers from root offsets. It conditionally converts each present subtable, short-circuiting on the first error. After dependency tables are built, it mirrors DC hard limits into `hwmgr->dyn_state` and builds valid clock arrays from selected dependency tables.

DPM parameter initialization copies ULV, voltage mode, power-control, and voltage lookup data from the root table. It enables `PHM_PlatformCaps_PowerControl` when the table provides a TDP overdrive limit.

Power-state enumeration reads the state array from the cached PowerPlay table. Entry decoding maps BIOS classification bits to generic PowerPlay flags, calls a caller-supplied callback with the Atom state entry and root table, and patches the boot state through `hwmgr->hwmgr_func->patch_boot_state()` when appropriate.

Uninitialization frees each runtime allocation in `phm_ppt_v2_information`, clears pointers, frees `hwmgr->dyn_state.cac_dtp_table`, and finally frees `hwmgr->pptable`.

## Dependencies

This file includes `vega10_processpptables.h`, `ppatomfwctrl.h`, `atomfirmware.h`, `pp_debug.h`, `cgs_common.h`, and `vega10_pptable.h`.

It depends on the packed AtomBIOS layouts from `vega10_pptable.h`, PowerPlay runtime structures reachable from `hwmgr.h`, allocation helpers such as `kzalloc_obj()` and `kzalloc_flex()`, little-endian conversion helpers, firmware table lookup through `smu_atom_get_data_table()`, and platform capability helpers `phm_cap_set()` and `phm_cap_unset()`.

## Integration Points

`vega10_pptable_funcs` integrates this parser with the generic hwmgr table lifecycle through `.pptable_init` and `.pptable_fini`.

The parser feeds `vega10_powertune.c` through `table_info->tdp_table`, `hwmgr->platform_descriptor.LoadLineSlope`, and power-control limits. It feeds `vega10_thermal.c` through `hwmgr->thermal_controller` and advanced fan-control parameters. It feeds broader power-state code through decoded `pp_power_state` entries and valid clock arrays.

`vega10_baco_set_cap()` is a targeted integration point that rechecks the PowerPlay table and sets `PHM_PlatformCaps_BACO` from `ulPlatformCaps`.

## Risks

The code trusts many root offsets after checking only whether they are nonzero. A malformed table could still point a subtable into invalid or mismatched data.

Initialization short-circuits on errors but does not visibly unwind earlier allocations inside `vega10_pp_tables_initialize()`. Callers must run the fini path after failed partial initialization or risk leaks.

`vega10_get_powerplay_table_entry()` checks `entry_index <= state_arrays->ucNumEntries`, but array indexing requires `< ucNumEntries`. The equality case would index one past the flexible array.

The DCEF workaround adds a 90000 clock level for one device/revision condition. That board-specific path can surprise tests that expect exact VBIOS entry counts.

PowerTune and fan-table revision logic maps all unknown PowerTune revisions to the latest variant and all fan revisions above 0xb to V3. That is forward-compatible only if later VBIOS layouts preserve the leading fields.

## Test and Build Signals

Build signals include `vega10_pptable.h` field compatibility, presence of PowerPlay allocation helpers, and callback signature compatibility for `vega10_get_powerplay_table_entry()`.

Runtime validation should exercise PP table init/fini, missing and cached `soft_pp_table` paths, state enumeration, boot-state patching, BACO cap setting, optional offset absence, and repeated init/fini for leaks.

Focused table coverage should include fan rev 10/0xb/>0xb, PowerTune rev 5/6/>6, GFX dependency rev 0/1/unsupported, voltage lookup tables with nonzero counts, PCIe tables longer than GFX DPM levels, and the DCEF 90000-clock workaround condition.
