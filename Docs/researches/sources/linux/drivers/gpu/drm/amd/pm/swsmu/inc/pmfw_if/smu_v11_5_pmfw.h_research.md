# Research: sources/linux/drivers/gpu/drm/amd/pm/swsmu/inc/pmfw_if/smu_v11_5_pmfw.h

## Purpose
- Defines SMU 11.5 PMFW feature bit positions and the packed firmware status table for VanGogh-era firmware.
- Supplements `smu11_driver_if_vangogh.h` with PMFW-owned feature-state reporting.

## Important APIs/Data Structures
- Includes `smu11_driver_if_vangogh.h` and forces one-byte packing with `#pragma pack(push, 1)`.
- `FEATURE_*_BIT` macros enumerate 60 firmware features, including CCLK/FCLK/SOCCLK/MP0/LCLK/SHUB/DCF/GFX DPM, deep-sleep clocks, VDDOFF, VCN, C-states, STAPM, CPPC, ISP, A55, CVIP DSP, ATHUB PG, and GFX EDC.
- `FwStatus_t` contains `DpmHandlerID`, `ActivityMonitorID`, a 64-bit `FeatureStatus`, DPM governor/handler IDs, current DPM indices, and infrastructure frequency limits.

## Control Flow
- The header is declarative; firmware updates `FwStatus_t` and driver/tools read it through the matching status-table path.
- Feature state is interpreted by testing bits in `FeatureStatus` against `FEATURE_*_BIT` positions.
- DPM handler and monitor IDs provide a snapshot of PMFW internal policy state rather than invoking code.

## Dependencies
- Depends on the VanGogh driver-interface header for broader table definitions.
- Requires driver and firmware to agree on one-byte packing and feature-bit ordering.
- Uses fixed-width integer types supplied through the included or including headers.

## Integration Points
- Used by SMU 11.5 power-management code for feature capability/status reporting and debug visibility.
- Connects PMFW feature naming to driver policy around clocks, power gating, CPPC, display, media, and low-power states.
- Status fields can support diagnostics for DPM behavior and infrastructure limits.

## Risks
- The 64-bit feature map spans bits above 31; callers must use 64-bit masks when checking high-numbered features.
- One-byte packing is part of the ABI and cannot be changed without corrupting firmware status interpretation.
- `ENABLE_DEBUG_FEATURES` suggests debug-oriented fields may be exposed; consumers should not treat them as stable policy controls unless firmware documents them.

## Test/Build Signals
- Build success confirms the VanGogh SMU code can include the status and feature definitions.
- Runtime signals include sane `FeatureStatus`, current DPM indices, and infrastructure max-frequency fields.
- Good validation includes toggling/querying features through PPSMC commands and checking the status table reflects expected PMFW state.
