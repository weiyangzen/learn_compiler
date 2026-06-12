# Research: sources/linux/drivers/gpu/drm/amd/pm/swsmu/inc/smu_v13_0_pptable.h

## Purpose
This header defines a generic/base SMU 13.0 PowerPlay table format. It provides platform cap bits, overdrive feature/setting enums, power-saving clock fields, and a top-level table wrapper with an embedded SMU 13.0 firmware PPT.

## Important APIs/Data Structures
- Revision/version constants: `SMU_13_0_TABLE_FORMAT_REVISION`, `SMU_13_0_PP_OVERDRIVE_VERSION`, and `SMU_13_0_PP_POWERSAVINGCLOCK_VERSION`.
- Platform caps: PowerPlay, SBIOS power-source notification, hardware DC, BACO, MACO, and shadow pstate.
- Enums: `SMU_13_0_ODFEATURE_CAP`, `SMU_13_0_ODFEATURE_ID`, `SMU_13_0_ODSETTING_ID`, and `SMU_13_0_PPCLOCK_ID`.
- Structs: `smu_13_0_overdrive_table`, `smu_13_0_power_saving_clock_table`, and `smu_13_0_powerplay_table`.

## Control Flow
The header contributes no executable logic. Common or board-specific SMU 13 code parses a table matching this layout, reads metadata, and moves the embedded SMC table into firmware-facing memory.

## Dependencies
- Includes `smu13_driver_if_v13_0.h` for the firmware `PPTable_t` type.
- Requires consumers to preserve the table's binary layout.

## Integration Points
- Serves as the base PowerPlay table contract for SMU 13.0 code that is not bound to a more specific 13.0.0 or 13.0.7 schema.
- OD fields integrate with common overdrive range reporting and edits.
- `software_shutdown_temp` and thermal/controller fields feed thermal policy setup.

## Risks
- The low table-format revision distinguishes it from later SMU 13 variant tables; callers must not assume all SMU13 tables are interchangeable.
- Struct arrays use fixed maximums, so bounds must be version-specific.
- The embedded SMC PPT type must correspond to the PMFW interface included here.

## Test/Build Signals
- Compile coverage comes from consumers including the table and accessing fields.
- Runtime validation should compare table revision and controller type before trusting firmware-facing data.
