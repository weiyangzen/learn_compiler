# Research: sources/linux/drivers/gpu/drm/radeon/trinityd.h

## Purpose
`trinityd.h` is the Trinity/Aruba register-definition header used by Radeon DPM code. It defines SMC address-space registers, MMIO registers, and bitfield helpers for DPM state programming, clock/power gating, thermal control, SMC messaging, and display/video clock policy.

## Important APIs/Data Structures
- SCLK DPM table registers: `SMU_SCLK_DPM_STATE_0_CNTL_0`, `_CNTL_1`, `_CNTL_3`, `_AT`, `_PG_CNTL`, and `SMU_SCLK_DPM_STATE_1_CNTL_0`.
- DPM control registers: `SMU_SCLK_DPM_CNTL`, `SMU_SCLK_DPM_TT_CNTL`, `SMU_SCLK_DPM_TTT`, `SMU_UVD_DPM_STATES`, and `SMU_UVD_DPM_CNTL`.
- NB and thermal registers include `NB_PSTATE_CONFIG`, `CG_THERMAL_INT_CTRL`, `GPU_CAC_AVRG_CNTL`, and `DC_CAC_VALUE`.
- SMC messaging and mutex registers include `SMC_MESSAGE_0`, `SMC_RESP_0`, `SMC_INT_REQ`, `SMU_SCRATCH_A`, and `SMU_SCRATCH0`.
- Bitfield macros encode masks, shifts, and values for clock dividers, VID, watermarks, NB P-state bounds, thermal thresholds, and power-gating control.

## Control Flow
- This header has no runtime control flow; it is consumed by C files to form register values.
- `trinity_dpm.c` uses these definitions when programming power levels, thermal thresholds, DPM state control, and gating.
- `trinity_smc.c` uses SMC messaging and scratch-register definitions.

## Dependencies
- It is a standalone header guarded by `_TRINITYD_H_`.
- Depends on conventional kernel integer types and bitwise expressions through including C files.

## Integration Points
- Bridges the driver’s policy structures to hardware register layout.
- Enables shared register access macros in Radeon code to program both SMC address space and MMIO space.
- Provides constants needed by `TRINITY_SIZEOF_DPM_STATE_TABLE` in `trinity_dpm.h`.

## Risks
- Incorrect masks/shifts or register offsets directly corrupt hardware programming.
- Similar naming across SMC and MMIO domains can cause writes to the wrong access path if a caller uses `WREG32` versus `WREG32_SMC` incorrectly.
- The file encodes hardware-specific assumptions and is not reusable across unrelated Radeon ASICs.

## Test/Build Signals
- Build validation is compile-time use by Trinity DPM and SMC code.
- Runtime validation is indirect: successful DPM table programming, SMC message exchange, and stable clock/power-gating behavior indicate definitions match hardware.
