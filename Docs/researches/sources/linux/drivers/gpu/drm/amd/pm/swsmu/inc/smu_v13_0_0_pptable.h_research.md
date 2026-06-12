# Research: sources/linux/drivers/gpu/drm/amd/pm/swsmu/inc/smu_v13_0_0_pptable.h

## Purpose
This header defines the PowerPlay table layout for SMU 13.0.0/Navi21-style ASICs. It records table revision metadata, platform caps, OD feature/setting enums, power-mode settings, clock IDs, and the top-level table containing an embedded SMU 13.0.0 firmware `PPTable_t`.

## Important APIs/Data Structures
- Revision/version constants: `SMU_13_0_0_TABLE_FORMAT_REVISION`, `SMU_13_0_0_PP_OVERDRIVE_VERSION`, and `SMU_13_0_0_PP_POWERSAVINGCLOCK_VERSION`.
- Capability and thermal-controller constants, including `SMU_13_0_0_PP_THERMALCONTROLLER_NAVI21`.
- OD enums: `SMU_13_0_0_ODFEATURE_CAP`, `SMU_13_0_0_ODFEATURE_ID`, `SMU_13_0_0_ODSETTING_ID`, and `SMU_13_0_0_PWRMODE_SETTING`.
- Structs: `smu_13_0_0_overdrive_table` and `smu_13_0_0_powerplay_table`.

## Control Flow
The header is a static layout contract. Runtime PPT setup code parses a VBIOS table, validates version/capabilities, copies the embedded SMC PPT into the driver table, and exposes OD or power-mode limits through common SMU sysfs paths.

## Dependencies
- Includes `smu13_driver_if_v13_0_0.h` for the embedded `PPTable_t`.
- Relies on exact binary compatibility with VBIOS/PMFW table producers.

## Integration Points
- Used by SMU 13.0.0 board code that needs Navi21-specific thermal/controller and OD field definitions.
- Platform caps connect to BACO/MACO, power source, and shadow-pstate support decisions.
- OD table fields integrate with common overdrive validation and commit paths.

## Risks
- It closely resembles `smu_v13_0_7_pptable.h`; using the wrong version can parse a table with plausible but wrong limits.
- `MAX_ODSETTING` and power-mode arrays require callers to use the version-specific bounds.
- Any struct packing or field-order change can break VBIOS compatibility.

## Test/Build Signals
- Header-only layout; compile signal comes from board-specific SMU 13.0.0 users.
- Runtime signals are PowerPlay table revision checks and successful SMC PPT transfer.
