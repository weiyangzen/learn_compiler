# Research: sources/linux/drivers/gpu/drm/amd/pm/swsmu/inc/pmfw_if/smu_v13_0_4_pmfw.h

## Purpose
- Defines SMU 13.0.4 PMFW feature bits and packed firmware status layout.
- Extends `smu13_driver_if_v13_0_4.h` with firmware feature-state and DPM-state reporting for an APU path with ISP/IPU support.

## Important APIs/Data Structures
- Includes `smu13_driver_if_v13_0_4.h` and uses `#pragma pack(push, 1)`.
- `FEATURE_*` macros define 59 feature positions, including ISP/IPU DPM, GFX/SOC/FCLK/LCLK/SHUB/DCF DPM, Z-states, DVO, CPPC, FASTBYPASS CLDO, ATHUB PG, ECO modes, MPCCX whisper mode, and deep-sleep ISP/IPU clocks.
- `FwStatus_t` carries handler IDs, `FeatureStatus`, DPM governor/handler IDs, current DPM indices, and infrastructure limits.

## Control Flow
- Driver reads `FwStatus_t` as a firmware-populated status snapshot.
- Feature checks use bit positions defined in this header, while associated commands live in the paired PPSMC header.
- DPM index fields reflect current PMFW policy decisions after workload and power-state changes.

## Dependencies
- Depends on exact binary compatibility with PMFW and on the included SMU 13.0.4 driver interface.
- Uses fixed-width integer types through the included context.
- Pairs with `smu_v13_0_4_ppsmc.h` for mailbox control of matching features and power states.

## Integration Points
- Used by SMU 13.0.4 AMDGPU support for debug, sysfs/hwmon-style status derivation, and policy checks.
- ISP/IPU feature bits integrate image/NPU-adjacent clock and power management with PMFW.
- CPPC, Z-state, and DVO bits connect firmware feature state to platform power policy.

## Risks
- Feature ordering differs from 13.0.1 and 13.0.5; sharing masks across ASIC versions is unsafe.
- `FeatureStatus` requires 64-bit masking.
- Packed layout changes require coordinated firmware updates.

## Test/Build Signals
- Build success confirms inclusion by SMU 13.0.4 code.
- Runtime validation should compare enabled feature query results with `FeatureStatus`, and verify ISP/IPU/GFX/VCN feature transitions under workload and idle.
- Suspend/resume and Z-state tests exercise several exposed low-power bits.
