# Research: sources/linux/drivers/gpu/drm/amd/pm/powerplay/hwmgr/pptable_v1_0.h

## Purpose
`pptable_v1_0.h` defines the packed AtomBIOS PowerPlay table layout used by Tonga-era and related AMD GPUs. It is the binary contract consumed by `process_pptables_v1_0.c` when translating VBIOS data into driver power-management structures.

## Important APIs/data structures
- `ATOM_Tonga_POWERPLAYTABLE` is the top-level table with platform caps, overdrive limits, and offsets to all subtables.
- State and dependency tables include `ATOM_Tonga_State_Array`, `ATOM_Tonga_SCLK_Dependency_Table`, `ATOM_Tonga_MCLK_Dependency_Table`, `ATOM_Tonga_MM_Dependency_Table`, `ATOM_Tonga_PCIE_Table`, and Polaris variants.
- Thermal and fan records include `ATOM_Tonga_Thermal_Controller`, `ATOM_Tonga_Fan_Table`, `ATOM_Fiji_Fan_Table`, and `ATOM_Polaris_Fan_Table`.
- Power and platform tables include `ATOM_Tonga_PowerTune_Table`, `ATOM_Fiji_PowerTune_Table`, `ATOM_Polaris_PowerTune_Table`, `ATOM_Tonga_PPM_Table`, `ATOM_Tonga_Hard_Limit_Table`, and `ATOM_Tonga_GPIO_Table`.
- Macros define table revision, platform capability bits, thermal-controller IDs, fan parameter masks, and state-classification bits.

## Control flow
The header has no executable flow. Its important behavior is structural: `#pragma pack(push, 1)` forces byte-exact layout, and flexible arrays with `__counted_by` express variable-length BIOS subtables.

## Dependencies
It includes `hwmgr.h` and uses AtomBIOS scalar typedefs such as `UCHAR`, `USHORT`, and `ULONG` plus `ATOM_COMMON_TABLE_HEADER`. Consumers also depend on endian conversion when reading multi-byte fields because the records come from little-endian firmware tables.

## Integration points
`process_pptables_v1_0.c` uses these definitions to locate subtables by offset, validate table revision and entry counts, convert records into `phm_ppt_v1_information`, and fill `pp_power_state` and VCE state data. Platform capability macros map into `PHM_PlatformCaps_*` bits in `hwmgr->platform_descriptor`.

## Risks
Because these structures mirror firmware bytes, any padding change or field-type change can break table parsing. Subtable offsets are trusted by parser code after limited validation, so corrupt or mismatched VBIOS data can lead to invalid reads. Some fields are named inconsistently, such as `usPCIELaneWidth` being declared as `UCHAR`, so parser assumptions should be checked carefully.

## Test/build signals
Build warnings around packed flexible arrays, `__counted_by`, or AtomBIOS typedefs are important. Runtime validation should exercise multiple table revisions: Tonga SCLK/PCIe records, Polaris SCLK/PCIe records, fan revisions below 8, equal to 8, and at least 9, plus missing optional offsets.
