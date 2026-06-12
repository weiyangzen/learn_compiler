# Research: sources/linux/drivers/gpu/drm/amd/pm/powerplay/hwmgr/vega20_pptable.h

## Purpose
This header defines the packed Vega20 AtomBIOS PowerPlay table format and related constants. It is the contract used by PPT processing code to validate VBIOS tables, extract platform caps, read OverDrive8 capabilities/ranges, read power-saving clock limits, and copy the embedded SMU `PPTable_t`.

## Important APIs/Data Structures
- Platform capability masks include PowerPlay, SBIOS power source, hardware DC, BACO, BAMACO, and shadow pstate support.
- `ATOM_VEGA20_TABLE_REVISION_VEGA20` defines the minimum supported table format revision.
- `enum ATOM_VEGA20_ODFEATURE_ID` identifies OD8 feature capability indexes.
- `enum ATOM_VEGA20_ODSETTING_ID` identifies OD8 setting min/max indexes such as GFXCLK limits, voltage curve points, UCLK max, power percentage, fan RPM, and temperature limits.
- `ATOM_VEGA20_OVERDRIVE8_RECORD` stores OD feature flags and per-setting min/max arrays.
- `ATOM_VEGA20_POWER_SAVING_CLOCK_RECORD` stores min/max clock arrays for named clock domains.
- `ATOM_Vega20_POWERPLAYTABLE` is the packed top-level VBIOS table, ending with the embedded `PPTable_t smcPPTable`.

## Control Flow
There is no runtime logic in the header. `vega20_processpptables.c` reads the structures after locating the AtomBIOS powerplay table, validates revisions and SMU version, then copies data into `phm_ppt_v3_information` and the Vega20 SMU table cache.

## Dependencies
The header depends on AtomBIOS scalar typedefs and `struct atom_common_table_header` being available through include order, and on `PPTable_t` from SMU11 table definitions. The `#pragma pack(push, 1)` contract is necessary because the structures mirror firmware/VBIOS binary layout.

## Integration Points
This is the schema between VBIOS data and driver policy. PPT processing uses it to set hardware caps, OD capability arrays, OD limits, power-saving clock arrays, software shutdown temperature, TDP/OD limits, and the initial SMU PPTable uploaded by `vega20_hwmgr.c`.

## Risks
- Binary layout changes must match VBIOS exactly; packing, field width, and ordering errors corrupt table parsing.
- The OD setting enum order must remain aligned with both VBIOS arrays and hwmgr OD8 setting indexes.
- Count fields must be clamped by consumers to avoid reading beyond fixed arrays.
- Endianness conversion is the responsibility of the processing code, not this schema.

## Test/Build Signals
Build signals include successful type resolution for AtomBIOS headers and `PPTable_t`. Runtime signals include successful PPT validation, correct OD range exposure, valid fan/power-saving clock limits, and successful SMU PPTable upload.
