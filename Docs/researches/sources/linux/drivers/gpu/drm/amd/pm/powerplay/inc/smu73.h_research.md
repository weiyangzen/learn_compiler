# Research: sources/linux/drivers/gpu/drm/amd/pm/powerplay/inc/smu73.h

## Purpose
This header provides common SMU73 ABI definitions for a later SMU7-generation discrete firmware interface. It defines DPM limits, DTE and thermal-loop dimensions, PID and DPM scoreboards, packed voltage encoding, soft registers, firmware header offsets, display configuration values, clock-gating masks, voltage-regulator configuration, clock-stretcher tables, and AVFS/VFT data structures.

## Important APIs/Data Structures
Core definitions include `SMU73_PIDController`, `SMU7_LocalDpmScoreboard`, packed `SMU_VoltageLevel` bit fields (`VDDC_MASK`, `VDDCI_MASK`, `PHASES_MASK`), `SMU7_VoltageScoreboard`, `SMU7_PCIeLinkSpeedScoreboard`, `SMU7_PowerScoreboard`, `SMU73_SoftRegisters`, `SMU73_Firmware_Header`, `SMU_ClockStretcherDataTable`, `SMU_CKS_LOOKUPTable`, `AgmAvfsData_t`, and `VFT_TABLE_t`.

## Control Flow
There is no executable logic. Firmware behavior is represented as scoreboards and tables: DPM scoreboards track PID state, clamp modes, FPS filtering, LED fields, and hysteresis; voltage scoreboards encode target/requested rail states; firmware headers point to table blocks loaded by the driver.

## Dependencies
The file relies on standard fixed-width integer types and uses unconditional `#pragma pack(push, 1)`. It defines common names also present in other SMU7x headers, so inclusion is normally generation-scoped. Discrete-specific consumers use `smu73_discrete.h`.

## Integration Points
`SMU73_Firmware_Header` maps firmware image metadata and table offsets for soft registers, DPM, fan, CAC, MC register, MC arb, fuse, globals, and clock stretcher data. Clock-gating and VR masks are integration constants for driver policy programming. AVFS/VFT tables support adaptive voltage-frequency scaling calibration.

## Risks
The packed `SMU_VoltageLevel` changed from a struct in SMU72 to a `uint32_t` bit field encoding here, so cross-generation assumptions are dangerous. Many generic type names collide with SMU72/SMU74/SMU75 variants. Pointer callbacks inside scoreboards make the structures firmware-internal in part. AVFS tables have fixed dimensions that must match firmware expectations.

## Test/Build Signals
Build signals include no duplicate `SID_OPTION`, `SMU7_LocalDpmScoreboard`, or `SMU_VoltageLevel` definitions in the active include graph. Runtime signals include firmware header parsing at `SMU7_FIRMWARE_HEADER_LOCATION`, stable DPM scoreboards, valid VFT/AVFS table use, and correct clock-gating/VR policy application.
