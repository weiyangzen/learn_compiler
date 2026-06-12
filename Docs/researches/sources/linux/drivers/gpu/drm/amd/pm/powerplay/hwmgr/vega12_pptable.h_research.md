# Research: sources/linux/drivers/gpu/drm/amd/pm/powerplay/hwmgr/vega12_pptable.h

## Purpose
`vega12_pptable.h` defines the packed AtomBIOS Vega12 PowerPlay table layout and the Vega12-specific IDs used to read overdrive limits, power-saving clock limits, thermal controller type, platform capability bits, and the embedded SMU `PPTable_t`.

## Important APIs/data structures
- `ATOM_VEGA12_PP_THERMALCONTROLLER_*` constants identify the thermal controller advertised by the table.
- `ATOM_VEGA12_PP_PLATFORM_CAP_*` bit masks describe platform capabilities such as PowerPlay, SBIOS power-source control, BACO, BAMACO, hardware DC, and shadow pstate support.
- `ATOM_VEGA12_TABLE_REVISION_VEGA12` is the minimum supported PowerPlay table revision checked by the parser.
- `enum ATOM_VEGA12_ODSETTING_ID` indexes the `ODSettingsMax` and `ODSettingsMin` arrays for GFXCLK, voltage curve points, UCLK, power percentage, fan RPM, target temperature, and operating temperature.
- `enum ATOM_VEGA12_PPCLOCK_ID` indexes power-saving clock arrays for GFX, VCLK, DCLK, ECLK, SOC, UCLK, DCEF, display, pixel, and PHY clocks.
- `ATOM_Vega12_POWERPLAYTABLE` is a packed BIOS table with common header, revision metadata, capability bits, thermal and power limits, clock-limit arrays, OD setting arrays, reserves, and embedded `PPTable_t smcPPTable`.

## Control flow
- The header has no executable flow.
- `vega12_processpptables.c` interprets an AtomBIOS data table as `ATOM_Vega12_POWERPLAYTABLE`, validates the format revision and structure size, reads scalar limits with endian conversion, copies OD and clock arrays, duplicates `smcPPTable`, and appends additional VBIOS SMU DPM information.

## Dependencies
- Depends on AtomBIOS common types such as `struct atom_common_table_header`, `UCHAR`, `USHORT`, and `ULONG`.
- Depends on `PPTable_t` from the Vega12 SMU driver interface, included by consumers before or alongside this header.
- The `#pragma pack(push, 1)` contract is required because this structure maps firmware-provided binary data.

## Integration points
- `vega12_processpptables.c` is the main consumer and uses all of the table fields that feed `hwmgr->pptable` and the SMU PPTable upload path.
- `vega12_hwmgr.c` depends on the parsed limits and duplicated `smcPPTable` when initializing the SMU table and thermal temperature range.
- Platform capability bits from this structure become generic `PHM_PlatformCaps_*` flags used across PowerPlay.

## Risks
- The structure must exactly match the BIOS binary layout; field size, packing, enum count, or ordering errors would corrupt subsequent parsing.
- Array index enums must stay synchronized with firmware table definitions; mismatches can apply an overdrive or clock limit to the wrong domain.
- The parser accepts any format revision greater than or equal to the Vega12 revision, so future incompatible table extensions could be misinterpreted if the prefix changes.

## Test/build signals
- Build signals include successful compilation with AtomBIOS and SMU interface headers and no packing/type-name failures.
- Runtime signals include successful `vega12_pp_tables_initialize()`, valid platform caps, nonzero thermal/power limits, copied OD limit arrays, and a usable SMU PPTable upload.
- Firmware-table validation should test both VBIOS-provided and soft PowerPlay table paths.
