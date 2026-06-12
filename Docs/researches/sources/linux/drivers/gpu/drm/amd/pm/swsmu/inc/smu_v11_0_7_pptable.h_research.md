# Research: sources/linux/drivers/gpu/drm/amd/pm/swsmu/inc/smu_v11_0_7_pptable.h

## Purpose
This header defines the PowerPlay table layout for SMU 11.0.7-class boards. It describes platform capability bits, thermal controller IDs, overdrive feature and setting enums, power-mode settings, power-saving clock fields, and the top-level `smu_11_0_7_powerplay_table` wrapper around the firmware SMC PPT.

## Important APIs/Data Structures
- Table revision constants: `SMU_11_0_7_TABLE_FORMAT_REVISION`, overdrive version, and power-saving-clock version.
- Platform caps: PowerPlay visibility, SBIOS power source, hardware DC, BACO, MACO, and shadow pstate.
- OD enums: `SMU_11_0_7_ODFEATURE_CAP`, `SMU_11_0_7_ODFEATURE_ID`, `SMU_11_0_7_ODSETTING_ID`, and `SMU_11_0_7_PWRMODE_SETTING`.
- Tables: `smu_11_0_7_overdrive_table`, `smu_11_0_7_power_saving_clock_table`, and `smu_11_0_7_powerplay_table`.

## Control Flow
The file has no executable flow. The driver receives or builds a PowerPlay table, checks the format revision and platform bits, then copies the embedded SMC PPT into the firmware driver table and uses OD/power-saving arrays for sysfs and profile limits.

## Dependencies
- Includes `smu11_driver_if_sienna_cichlid.h` for the embedded SMC `PPTable_t` type.
- Depends on ATOM/VBIOS PowerPlay table consumers preserving the struct layout.

## Integration Points
- Used by Sienna Cichlid/Navi2x-style SMU11 board code rather than the Arcturus SMU 11.0 base table.
- The `platform_caps` field feeds BACO/MACO and power-source behavior.
- OD setting arrays integrate with common overdrive edit/commit paths.

## Risks
- The struct is an on-wire/on-firmware table layout; padding or field order changes can break VBIOS parsing.
- `SMU_11_0_7_MAX_ODSETTING` is larger than older SMU 11.0 tables, so generic code must use the matching version constants.
- Thermal-controller IDs are board-family-specific and should not be treated as universal.

## Test/Build Signals
- Header-only layout; build signal is inclusion by the relevant PPT implementation.
- Runtime signals include PowerPlay table revision checks and successful PPTable transfer to PMFW.
