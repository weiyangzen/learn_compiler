# Research: sources/linux/drivers/gpu/drm/amd/pm/powerplay/inc/smu9.h

## Purpose
This header defines common SMU9 feature, workload, ULV client, and firmware status bit mappings. It is a compact ABI header for MP1/SMU9 firmware status reporting and feature-mask construction.

## Important APIs/Data Structures
The file defines feature bit positions for DPM prefetcher, GFXCLK, UCLK, SOCCLK, UVD, VCE, ULV, MP0CLK, LINK, DCEFCLK, AVFS, deep-sleep clocks, PPT/TDC/thermal, per-CU clock gating, RM, AC/DC, VR hot, firmware CTF, LED display, fan control, fast PPT, GFX EDC, ACG, PCC limit control, and spare bits. Corresponding `FFEATURE_*_MASK` macros construct masks for many features. Workload bits cover VR, FRTC, video, and compute. ULV client masks identify blocks that can block or request ULV. `FwStatus_t` maps MP1 external scratch registers into current and target 4-bit DPM levels for GFXCLK, UVD, VCE, LCLK, MP0CLK, UCLK, SOCCLK, and DCEFCLK.

## Control Flow
There is no executable control flow. Firmware writes scratch-register status fields; host code interprets the packed bit-field structure and feature masks.

## Dependencies
The file relies on fixed-width integer types and uses 1-byte packing. It has no includes. Feature masks assume 32-bit mask construction.

## Integration Points
Feature masks integrate with SMU9 feature enable/disable command paths. Workload bits integrate with power profile selection. ULV client masks integrate with low-voltage residency decisions. `FwStatus_t` integrates with MP1 external scratch register reads for current/target DPM status reporting.

## Risks
`FEATURE_FAST_PPT_MASK` references `FAST_PPT_BIT`, but the declared bit name is `FEATURE_FAST_PPT_BIT`; this is a compile-time risk if that macro is used. Bit-field layout in `FwStatus_t` is compiler-ABI sensitive, although the packed structure documents the intended scratch-register nibble mapping. Mask names are inconsistent between `FFEATURE_*` and `FEATURE_*`, which can cause misuse.

## Test/Build Signals
Build should exercise all feature mask macros to catch undefined bit names. Runtime signals include current/target DPM nibbles matching raw MP1 scratch values and feature masks enabling the intended SMU9 firmware features without unknown-feature errors.
