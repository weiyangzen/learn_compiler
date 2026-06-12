# Research: sources/linux/drivers/gpu/drm/amd/pm/powerplay/hwmgr/processpptables.c

## Purpose
`processpptables.c` is the legacy AtomBIOS PowerPlay table parser. It converts older `ATOM_PPLIB_*` table generations into `hwmgr` dynamic state, thermal-controller settings, overdrive limits, clock-voltage dependency tables, phase-shedding data, multimedia clock limits, and power-state records.

## Important APIs/data structures
- `pptable_funcs` exposes parser initialization, finalization, and VCE-state callbacks.
- `pp_tables_get_response_times()`, `pp_tables_get_num_of_entries()`, and `pp_tables_get_entry()` are public query helpers declared in `processpptables.h`.
- Offset helpers locate VCE, UVD, SAMU, ACP, PowerTune, PPM, and SCLK/VDDGFX subtables in extended headers.
- Conversion helpers allocate `phm_clock_voltage_dependency_table`, multimedia dependency tables, `phm_cac_tdp_table`, `phm_cac_leakage_table`, `phm_phase_shedding_limits_table`, and `phm_ppm_table`.

## Control flow
`pp_tables_initialize()` skips full initialization for Raven, otherwise it marks the PPTable for upload, fetches/caches the PowerPlay table, sets platform caps, initializes thermal and overdrive data, builds dependency tables, initializes DPM2 parameters, and parses phase-shedding limits. `pp_tables_get_entry()` handles two table formats: revision >= 6 uses variable-length `ATOM_PPLIB_STATE_V2` entries and arrays, while older revisions use fixed-size state entries. It fills non-clock state fields, then calls a backend callback for each clock level.

## Dependencies
The file depends on AtomBIOS table definitions in `pptable.h`, firmware table access through `smu_atom_get_data_table()`, Linux allocation APIs, PCI device IDs for special fan handling, endian helpers, and `hwmgr` platform-capability and dynamic-state structures. For Raven, it uses an embedded `soft_dummy_pp_table`.

## Integration points
SMU10 selects this parser by assigning `hwmgr->pptable_func = &pptable_funcs`. Other ASIC managers use the public helpers to build ASIC-specific `pp_power_state` objects. Parsed data is written primarily into `hwmgr->dyn_state`, `hwmgr->platform_descriptor`, and `hwmgr->thermal_controller`.

## Risks
The parser performs extensive pointer arithmetic over firmware-provided offsets; many optional offsets are checked, but malformed tables can still expose out-of-range reads. Entry-index checks use `>` rather than `>=` in several paths, which is sensitive for zero-based entries. Initialization returns early for Raven, so callers must tolerate missing dynamic-state tables or rely on SMU10 hardcoded/fetched clock tables instead. Partial allocation failures require `pp_tables_uninitialize()` to run to free already-created tables.

## Test/build signals
Useful tests include legacy revisions below 6, revision 6+ variable states, extended-header sizes v2 through v9, missing multimedia subtables, Raven dummy-table behavior, and cleanup after injected allocation failures. Build warnings around packed AtomBIOS structs, pointer casts, and duplicate or unreachable statements should be treated as signals because this code is table-layout sensitive.
