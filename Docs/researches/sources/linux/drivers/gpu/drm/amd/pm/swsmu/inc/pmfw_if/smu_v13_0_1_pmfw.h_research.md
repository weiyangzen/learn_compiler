# Research: sources/linux/drivers/gpu/drm/amd/pm/swsmu/inc/pmfw_if/smu_v13_0_1_pmfw.h

## Purpose
- Defines SMU 13.0.1 PMFW feature bits and packed firmware status layout for Yellow Carp-style firmware.
- Extends `smu13_driver_if_yellow_carp.h` with PMFW feature-state visibility.

## Important APIs/Data Structures
- Includes `smu13_driver_if_yellow_carp.h` and uses one-byte packing.
- `FEATURE_*` macros define 61 feature positions, including CCLK/FCLK/SOCCLK/MP0/LCLK/SHUB/DCF/GFX DPM, Z-states, SmartShift, CPPC, DF C-states, VDDOFF/Z-state ECO, CC6, and deep-sleep clocks.
- `FwStatus_t` reports handler IDs, activity monitor ID, 64-bit `FeatureStatus`, DPM governor/handler IDs, current DPM indices, infrastructure limits, and spare fields.

## Control Flow
- Firmware writes `FwStatus_t`; driver/debug code reads and decodes it.
- Feature status checks compare `FeatureStatus` bits against the defined feature positions.
- DPM index fields snapshot current firmware-selected operating points.

## Dependencies
- Depends on the Yellow Carp driver-interface header for broader table definitions.
- Depends on PMFW using the same one-byte-packed struct layout and feature numbering.
- Pairs with `smu_v13_0_1_ppsmc.h` for commands that influence or query this state.

## Integration Points
- Used by AMDGPU SMU 13.0.1 support to expose feature status and debug PMFW policy.
- Connects feature bits to driver decisions around low power, clocks, CPPC, SmartShift, and media/display power.
- DPM status can be correlated with telemetry and user-visible clock reporting.

## Risks
- `FeatureStatus` is 64-bit; high-bit features require 64-bit masks.
- Any reordering of feature bits is an ABI break with firmware.
- One-byte packing must be preserved across compilers and includes.

## Test/Build Signals
- Build success confirms header inclusion.
- Runtime validation should compare feature query PPSMC results with `FwStatus_t.FeatureStatus`, and check DPM index changes under workload and idle transitions.
- Suspend/resume and Z-state tests are useful because this header exposes many low-power feature bits.
