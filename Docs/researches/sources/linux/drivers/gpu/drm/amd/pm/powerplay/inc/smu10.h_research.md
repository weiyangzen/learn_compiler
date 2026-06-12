# Research: sources/linux/drivers/gpu/drm/amd/pm/powerplay/inc/smu10.h

## Purpose

`smu10.h` defines SMU10 feature bits, workload bits, firmware status layout, and table IDs. It describes the host-visible control/status ABI for SMU10-era power-management features.

## Important APIs/data structures

- `FEATURE_*_BIT` macros assign bit positions for controllers, DPM domains, deep-sleep domains, ULV, VDDOFF, GFXOFF-related behavior, power/thermal limiters, core C-states, and spare feature slots up to `NUM_FEATURES` of 64.
- `FEATURE_*_MASK` macros convert selected feature bits into masks. Bits above 31 are still written with `1 << bit` in this file for several definitions, while later ABIs sometimes use `1ULL`.
- Workload bits include fullscreen 3D, video, VR, compute, custom, and count.
- `FwStatus_t` maps MP1 external scratch registers into current and target DPM levels for ACP/ISP/VCN/LCLK/MP0CLK/FCLK/SOCCLK/DCEFCLK, SHUBCLK, ULV/S0i2/whisper status, and `FeatureStatus[2]`.
- Table IDs include BIOS interface, watermarks, custom DPM, PM status log, DPM clocks, momentary PM, and count.

## Control flow

There are no functions. Host code can use feature masks to enable, disable, or query SMU10 features and can read `FwStatus_t` from scratch/status registers to understand current target levels and feature enablement. Table IDs select which SMU-owned table is transferred through the generic SMU table-manager path.

## Dependencies

The header uses fixed-width integer types and `#pragma pack(push, 1)` to preserve firmware-visible layout. It assumes normal kernel integer typedefs are available before inclusion.

## Integration points

`smu10.h` integrates with hardware-manager and SMU-manager paths that send SMU messages, transfer tables, parse firmware status, and map workload policy to SMU feature controls. It is conceptually paired with `smu10_driver_if.h`, which defines watermarks, custom DPM coefficients, and DPM clock table layouts.

## Risks

Feature masks using plain `1 << bit` can overflow a 32-bit `int` for feature bits 32 and above unless callers cast or use 64-bit storage carefully. `FwStatus_t` uses C bitfields, so layout is compiler- and endian-sensitive even though the structure is packed; consumers should be tied to the expected kernel/compiler ABI. Feature and table IDs are firmware ABI constants and must remain synchronized with SMU firmware.

## Test/build signals

Build signals include successful compilation of SMU10 code using packed `FwStatus_t` and feature masks. Runtime signals include correct SMU feature-status queries, stable DPM level reporting from scratch registers, valid table transfers for IDs `0` through `5`, and correct workload behavior under video, VR, compute, and custom modes.
