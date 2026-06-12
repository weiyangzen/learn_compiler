# Research: sources/linux/drivers/gpu/drm/amd/pm/swsmu/inc/smu_v14_0_2_pptable.h

## Purpose
This header defines SMU 14.0.2 PowerPlay table schemas, including both standard and custom table variants. It provides platform caps, OD software feature enums, power-mode setting enums, table-source selection, and top-level PowerPlay wrappers around SMU14 firmware PPT payloads.

## Important APIs/Data Structures
- Revisions: `SMU_14_0_2_TABLE_FORMAT_REVISION` and `SMU_14_0_2_CUSTOM_TABLE_FORMAT_REVISION`.
- Platform caps include PowerPlay, power-source notification, hardware DC, BACO, MACO, shadow pstate, LED support, and mobile overdrive.
- OD enums: `SMU_14_0_2_OD_SW_FEATURE_CAP`, `SMU_14_0_2_OD_SW_FEATURE_ID`, `SMU_14_0_2_OD_SW_FEATURE_SETTING_ID`, and custom OD variants.
- Table structs: `smu_14_0_2_overdrive_table`, `smu_14_0_2_powerplay_table`, `smu_14_0_2_custom_overdrive_table`, and `smu_14_0_3_custom_powerplay_table`.
- `enum smu_14_0_3_pptable_source` describes PPT source selection.

## Control Flow
There is no executable flow. Runtime code selects a standard or custom PowerPlay table source, checks revisions, then copies/interprets the embedded PMFW table and OD metadata according to the struct selected.

## Dependencies
- Includes `smu14_driver_if_v14_0_2.h` for the standard embedded SMC table type.
- Includes `smu14_driver_if_v14_0_3.h` for the custom table payload.
- Depends on exact VBIOS/firmware binary layout compatibility.

## Integration Points
- Used by SMU 14.0.2/14.0.3-family PPT code that supports both stock and custom PowerPlay data.
- Mobile overdrive and LED platform caps expose board-specific capabilities to higher-level policy.
- Custom OD structs integrate with enhanced tuning paths distinct from the standard OD table.

## Risks
- The file mixes 14.0.2 naming with 14.0.3 custom table structures, so consumers must choose the matching source and embedded type carefully.
- The overdrive version comment still marks the standard OD version as TODO, which is a review signal for ABI stability.
- Multiple OD schemas increase the chance of applying the wrong bounds or feature bit positions.

## Test/Build Signals
- Compile coverage should include both standard and custom table consumers.
- Runtime signals are table-source selection, revision checks, and successful firmware table transfer.
