# Research: sources/linux/drivers/gpu/drm/xlnx/zynqmp_dp.h

## Purpose
Declares the public DisplayPort controller interface for the ZynqMP DPSUB driver.

## Important APIs/Data Structures
The header forward declares `struct zynqmp_dp` and `struct zynqmp_dpsub`. It exposes vblank controls, probe/remove, and DP audio controls for channel count, enable/disable, and N/M programming.

## Control Flow
There is no executable flow. KMS calls vblank helpers, the platform driver calls probe/remove, and optional audio code calls audio helpers.

## Dependencies
The header has no heavy includes and relies on forward declarations. Implementation dependencies remain private to `zynqmp_dp.c`.

## Integration Points
This is the contract between DP, KMS, platform subsystem, and optional audio modules.

## Risks
Callers must only use `struct zynqmp_dp *` after successful `zynqmp_dp_probe()`. Audio helpers are meaningful only when the DP controller and audio clocks are initialized.

## Test/Build Signals
Compile checks prototype consistency across DP, KMS, DPSUB, and audio files. Runtime validation comes from bridge registration, vblank IRQs, and audio playback setup.
