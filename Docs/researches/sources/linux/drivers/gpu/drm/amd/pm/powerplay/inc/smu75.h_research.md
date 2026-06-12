# Research: sources/linux/drivers/gpu/drm/amd/pm/powerplay/inc/smu75.h

## Purpose
This header provides common packed SMU75 definitions for a discrete SMU7-family firmware interface. It defines level limits, DTE and thermal loop sizes, exponential calibration constants, DPM and voltage scoreboards, soft registers, firmware header layout, clock-gating and VR masks, clock-stretcher/CKS tables, AVFS/VFT data, SCKS optional fields, and power-sharing structures.

## Important APIs/Data Structures
Key types include `SMU75_PIDController`, `SMU7_LocalDpmScoreboard`, packed `SMU_VoltageLevel`, `SMU7_VoltageScoreboard`, `SMU7_PCIeLinkSpeedScoreboard`, `SMU7_PowerScoreboard`, `SMU75_SoftRegisters`, `SMU75_Firmware_Header`, `SMU_ClockStretcherDataTable`, `VFT_TABLE_t`, `GB_VDROOP_TABLE_t`, `SMU_QuadraticCoeffs`, `AVFS_CksOff_AvfsGbv_t`, `AVFS_CksOff_BtcGbv_t`, `AVFS_meanNsigma_t`, `AVFS_Sclk_Offset_t`, and `Power_Sharing_t`.

## Control Flow
The file contains no executable control flow. It defines firmware control state as packed data: DPM scoreboards carry clamp/FPS/SCKS state, soft registers carry enabled masks and activity averages, and firmware header fields locate table blocks for DPM, AVFS, power sharing, and multimedia voltage data.

## Dependencies
It relies on fixed-width integer types and unconditionally enables 1-byte packing for its ABI structs. `SMU__DGPU_ONLY` is defined in this header, enabling discrete-only DTE values. Optional SCKS fields are guarded by `SMU__FIRMWARE_SCKS_PRESENT__1`.

## Integration Points
Firmware header offsets integrate with DPM, fan, CAC, MC, fuse, globals, clock-stretcher, VFT, AVFS CKS-off, multimedia AVFS, power-sharing, mean/sigma, and SCLK offset tables. Feature and clock-gating masks are used by the driver to enable or disable SMU-managed blocks and graphics/system gating policy.

## Risks
Two feature-mask macros appear inconsistent with the surrounding naming: `FEATURE_FAST_PPT_MASK` references `FAST_PPT_BIT`, while the defined bit name is `FEATURE_FAST_PPT_BIT`. This can be a compile risk if the macro is used. The header shares common `SMU7_*` type names with other SMU7x headers. Optional SCKS fields alter struct layout and require firmware/driver macro agreement.

## Test/Build Signals
Build signals include successful parsing of feature masks and optional SCKS paths. Runtime signals include firmware header table offsets being accepted, correct enabled-level soft registers, stable DPM/FPS state, valid AVFS tables, and power-sharing counters updating when enabled.
