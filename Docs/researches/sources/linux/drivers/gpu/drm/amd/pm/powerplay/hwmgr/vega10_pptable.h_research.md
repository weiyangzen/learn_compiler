# Research: sources/linux/drivers/gpu/drm/amd/pm/powerplay/hwmgr/vega10_pptable.h

## Purpose

`vega10_pptable.h` defines the packed AtomBIOS PowerPlay table layout for Vega10. It is the source-side schema used by `vega10_processpptables.c` to interpret VBIOS-provided platform caps, state arrays, clock/voltage dependency tables, fan tables, thermal controller data, power-tune limits, hard limits, PCIe levels, and voltage lookup tables.

## Important APIs and Data Structures

There are no functions. The file is a packed data contract guarded by `#pragma pack(push, 1)` and `#pragma pack(pop)`.

The root structure is `ATOM_Vega10_POWERPLAYTABLE`. It contains the common table header, revision and size fields, platform caps, overdrive limits, ULV and voltage-mode settings, and offsets to all subtables.

Important subtable structures include `ATOM_Vega10_State_Array` and `ATOM_Vega10_State`; generic clock records such as `ATOM_Vega10_CLK_Dependency_Record`; specific GFX/MCLK/MM/PCIe dependency records; voltage lookup tables; `ATOM_Vega10_Fan_Table`, `_V2`, and `_V3`; `ATOM_Vega10_Thermal_Controller`; `ATOM_Vega10_VCE_State_Table`; `ATOM_Vega10_PowerTune_Table`, `_V2`, and `_V3`; and `ATOM_Vega10_Hard_Limit_Table`.

Important constants include table revision `ATOM_Vega10_TABLE_REVISION_VEGA10`, platform caps for PowerPlay, BIOS power source, hardware DC, BACO, and PCC/thermal-signal combination, thermal controller type IDs, fan parameter masks, classification bits, and voltage mode selectors.

## Control Flow

This header has no runtime control flow, but the offset fields in `ATOM_Vega10_POWERPLAYTABLE` define parser control flow. A consumer reads the root table, validates revision and required offsets, then converts each nonzero offset into a subtable pointer relative to the root table address.

Revision fields inside subtables select variant layouts. Fan tables distinguish original, V2, and V3 layouts. PowerTune tables distinguish revisions with explicit SCL/SDA fields versus compact I2C line IDs and later boost-temperature/boost-clock fields. GFX clock dependency revision 1 adds ACG enable metadata.

## Dependencies

The structures use AtomBIOS-style scalar typedefs such as `UCHAR`, `USHORT`, and `ULONG`, plus `struct atom_common_table_header`. The consumer is responsible for little-endian conversion; the header only declares the byte layout.

The schema is consumed directly by `vega10_processpptables.c`, which maps these packed records into runtime PowerPlay structures such as `phm_ppt_v2_information`, `phm_tdp_table`, fan-control parameters, voltage dependency tables, and platform descriptor fields.

## Integration Points

The table offsets integrate firmware/VBIOS data with the driver. `usPowerTuneTableOffset` feeds power containment and thermal limit setup. Clock dependency offsets feed DPM tables. `usFanTableOffset` and `usThermalControllerOffset` feed fan and thermal controller initialization. `usHardLimitTableOffset` feeds DC hard limits. `ulPlatformCaps` controls platform capability bits such as BACO support.

The classification constants integrate VBIOS power states with generic `pp_power_state` classification flags through the parser's classification conversion.

## Risks

Because the file defines packed firmware structures, field order, field size, and alignment are ABI-sensitive. Any change can break VBIOS parsing.

Most subtables use flexible arrays. Consumers must validate `ucNumEntries` and allocate enough runtime storage before indexing.

The root offsets are raw 16-bit offsets from the table base. Missing, zero, stale, or malformed offsets can point consumers into invalid data if not checked before use.

Subtable revision handling is critical. Treating a revision 5 PowerTune table as revision 6 or 7 would misinterpret I2C line fields and boost fields. Treating GFX dependency revision 1 as revision 0 would lose ACG metadata and misstep through records.

## Test and Build Signals

Build signals include successful compilation with AtomBIOS scalar types and common header definitions visible. Since this is a schema header, most failures appear in parser code as field-name or type mismatches.

Runtime validation should cover PowerPlay tables with fan table rev 10, 0xb, and later; PowerTune rev 5, 6, and later; GFX dependency rev 0 and 1; empty or missing optional offsets; and valid/invalid state array counts. Successful parsing should produce coherent platform caps, DPM tables, fan limits, thermal limits, and BACO capability.
