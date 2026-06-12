# Research: sources/linux/drivers/gpu/drm/amd/pm/swsmu/inc/pmfw_if/smu_v13_0_5_pmfw.h

## Purpose
- Defines SMU 13.0.5 PMFW feature bits and packed firmware status layout.
- Targets a feature set with data calculation, PPT/TDC/thermal/FIT/EDC, CCLK/FCLK/LCLK, PSI7, DLDO, fabric and GMI/XGMI controls, PCIe speed control, GFX DPM/GFXOFF, VCN, DCFCLK, ATHUB PG, and deep-sleep clocks.

## Important APIs/Data Structures
- Includes `smu13_driver_if_v13_0_5.h` and applies one-byte packing.
- `FEATURE_*_BIT` macros define 50 feature positions, noticeably different from other SMU 13 variants.
- `FwStatus_t` reports handler IDs, activity monitor ID, `FeatureStatus`, DPM governor/handler IDs, current DPM indices, infrastructure limits, and spare fields.

## Control Flow
- PMFW updates the packed status structure; driver/debug code reads and decodes it.
- Feature interpretation is by bit position, not by enum value from other ASICs.
- DPM index fields provide the current firmware-selected frequency level snapshot.

## Dependencies
- Depends on `smu13_driver_if_v13_0_5.h` for wider table definitions.
- Depends on exact PMFW agreement for one-byte packing and bit ordering.
- Pairs with `smu_v13_0_5_ppsmc.h` for command IDs.

## Integration Points
- Used by SMU 13.0.5 support to report firmware feature state and clock policy.
- Integrates with GMI/XGMI and PCIe speed-controller features that are not common to every SMU 13 APU header.
- GFXOFF and VCN bits connect with media and graphics low-power driver policy.

## Risks
- The bit numbering is variant-specific; using masks from 13.0.1 or 13.0.4 would be wrong.
- `FeatureStatus` spans beyond 32 bits, so 64-bit masks are needed for high features such as GFXOFF.
- Packed ABI changes can corrupt all following fields.

## Test/Build Signals
- Build success validates inclusion.
- Runtime tests should compare feature-query messages with `FeatureStatus`, and exercise GFXOFF, VCN, PCIe speed, and DPM transitions.
- Telemetry should show plausible DPM current indices after workload changes.
