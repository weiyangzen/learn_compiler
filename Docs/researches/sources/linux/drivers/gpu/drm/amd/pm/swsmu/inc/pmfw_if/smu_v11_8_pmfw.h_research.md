# Research: sources/linux/drivers/gpu/drm/amd/pm/swsmu/inc/pmfw_if/smu_v11_8_pmfw.h

## Purpose
- Defines SMU 11.8 PMFW feature bits, masks, and packed firmware status layout.
- Focuses on CCLK/GFX/FCLK/SOC DPM, deep-sleep clocks, throttling, calibration, power limits, and low-power/debug status.

## Important APIs/Data Structures
- `FEATURE_*_BIT` macros define a 64-feature namespace, including controller, DPM, deep-sleep, throttling, calibration, PPT/STAPM, and spare bits.
- `FEATURE_*_MASK` macros provide precomputed single-bit masks for commonly used low feature bits.
- `FwStatus_t` contains handler IDs, activity monitor ID, `FeatureStatus`, DPM governor/handler IDs, DPM indices, infrastructure limits, and spare padding.
- One-byte packing via `#pragma pack(push, 1)` is part of the firmware table contract.

## Control Flow
- Runtime code reads the firmware status table and checks feature bits or DPM indices; no functions are defined here.
- PMFW updates status fields as its internal handlers and governors change.
- Driver policy can correlate current DPM indices and infrastructure limits with mailbox commands from the paired PPSMC header.

## Dependencies
- Depends on firmware and driver sharing exact packed layout and bit numbering.
- Uses fixed-width integer types from the including kernel context.
- Pairs with `smu_v11_8_ppsmc.h` for command-level interaction.

## Integration Points
- Used by SMU 11.8 driver code for feature reporting, debug, and telemetry interpretation.
- The feature map aligns low-power and throttle mechanisms with policy decisions in the AMDGPU power stack.
- Mask definitions provide direct integration points for simple feature tests.

## Risks
- Mask macros use `1 << bit`, which is only safe for low bits; high-bit checks require 64-bit-aware handling.
- Packed status layout must not be changed independently from firmware.
- Spare feature bits should not be repurposed without matching firmware versioning.

## Test/Build Signals
- Compile success verifies that SMU 11.8 code sees the expected feature/status definitions.
- Runtime checks should confirm feature status values, DPM current indices, and infrastructure max frequencies are plausible after boot and workload transitions.
- Feature enable/query PPSMC tests should be compared with the status table.
