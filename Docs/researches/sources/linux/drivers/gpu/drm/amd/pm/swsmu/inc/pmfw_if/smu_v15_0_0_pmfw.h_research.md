# Research: sources/linux/drivers/gpu/drm/amd/pm/swsmu/inc/pmfw_if/smu_v15_0_0_pmfw.h

## Purpose
- Defines SMU 15.0.0 PMFW feature bits, firmware header shape, and packed firmware status layout.
- Extends `smu15_driver_if_v15_0_0.h` with feature-state and firmware-image metadata for the SMU 15 generation.

## Important APIs/Data Structures
- Includes `smu15_driver_if_v15_0_0.h` and uses one-byte packing.
- `FEATURE_*` macros define 64 feature positions, including VCN, NPU, VPE, DACCCLK, low-power DCN clocks, Z8, PCC, SPM, DVO, CPPC, CSTATE boost, ATHUB/MMHUB PG, P3T, FP/SC DIDT, and deep-sleep clock domains.
- `SMU_Firmware_Header` records firmware image metadata and references `SMU_Firmware_Footer`.
- `FwStatus_t` reports handler IDs, `FeatureStatus`, DPM governor/handler IDs, DPM current indices, infrastructure limits, and spare fields.

## Control Flow
- Firmware loading code can inspect `SMU_Firmware_Header` metadata.
- PMFW updates `FwStatus_t`; driver code reads it to report enabled/running features and DPM state.
- Feature control commands in the paired PPSMC header can be correlated with `FeatureStatus`.

## Dependencies
- Depends on exact PMFW agreement for one-byte-packed status layout and feature ordering.
- Depends on the SMU 15.0.0 driver-interface header for table payload definitions.
- Pairs with `smu_v15_0_0_ppsmc.h` for mailbox messages.

## Integration Points
- Used by AMDGPU SMU 15.0.0 firmware loading and power-management status code.
- Feature bits integrate NPU, VPE, VCN, display, CPPC, low-power, and power-gating features with driver policy.
- Firmware header metadata integrates with version and image-management checks.

## Risks
- `NUM_FEATURES` is 64; callers must use 64-bit masks and avoid undefined shifts.
- Feature names and positions are generation-specific; copying masks from SMU 14 will misreport state.
- Firmware header/footer typedefs must stay in sync with firmware image format.

## Test/Build Signals
- Compile success confirms status/header definitions are available.
- Runtime validation should check firmware header parsing, enabled feature status, DPM indices, and transitions for NPU/VPE/VCN/GFX/display low-power states.
- Version negotiation through PPSMC should match the expected driver interface.
