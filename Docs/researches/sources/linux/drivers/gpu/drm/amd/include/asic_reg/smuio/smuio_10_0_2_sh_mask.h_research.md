# Research: sources/linux/drivers/gpu/drm/amd/include/asic_reg/smuio/smuio_10_0_2_sh_mask.h

## Purpose
This generated AMDGPU register-field header defines shift and mask constants for the SMUIO 10.0.2 registers named in the paired offset header. It describes how to decode package identity, pin straps, scratch registers, reset state, golden TSC values, virtual reset requests, display timer interrupts, interrupt-handler credit/masks, and SVI0 telemetry fields.

## Important APIs/Data Structures
- The file exports preprocessor macros only, with `<REGISTER>__<FIELD>__SHIFT` and `<REGISTER>__<FIELD>_MASK` pairs for each field.
- `SMUIO_MCM_CONFIG` fields describe `DIE_ID`, `PKG_TYPE`, `SOCKET_ID`, `PKG_SUBTYPE`, `CONSOLE_K`, and `CONSOLE_A`.
- `IP_DISCOVERY_VERSION` and `SCRATCH_REGISTER0` through `SCRATCH_REGISTER7` are full-width 32-bit fields.
- Reset and graphics-power fields include `SMUIO_MP_RESET_INTR`, `SMUIO_SOC_HALT__WDT_FORCE_*`, and `SMUIO_GFX_MISC_CNTL__SMU_GFX_cold_vs_gfxoff`, `PWR_GFXOFF_STATUS`, `PWR_GFX_DLDO_CLK_SWITCH`, and `PWR_GFX_RLC_CGPG_EN`.
- CCX/timekeeping fields include `PWROK_REFCLK_GAP_CYCLES`, upper/lower golden TSC increment and count registers, SOC/GFX shadow registers, and `SOC_GAP_PWROK`.
- Software timer and interrupt fields include `PWR_VIRT_RESET_REQ__VF_FLR`, `PWR_VIRT_RESET_REQ__PF_FLR`, `PWR_DISP_TIMER*_CONTROL`, `PWR_DISP_TIMER_GLOBAL_CONTROL`, and `PWR_IH_CONTROL`.
- SVI0 fields expose `SVI0_PLANE0_IDDCOR`, `SVI0_PLANE0_VDDCOR`, and `CURRENT_SVI0_PLANE0_VID`.

## Control Flow
This header has no runtime control flow. Consumers use the masks and shifts during register read/modify/write operations: extract with `(value & MASK) >> SHIFT`, or compose by shifting field values and applying the corresponding mask.

## Dependencies
- The file has no direct `#include` dependencies and is guarded by `_smuio_10_0_2_SH_MASK_HEADER`.
- It is paired with `smuio_10_0_2_offset.h`, which provides the register offsets and base indices.
- Runtime use depends on AMDGPU register helpers and ASIC dispatch code outside this header to select SMUIO 10.0.2 hardware.

## Integration Points
- Discovery and topology code can decode `SMUIO_MCM_CONFIG` and `IO_SMUIO_PINSTRAP` after reading the matching offsets.
- Reset paths can set or inspect watchdog-forced `PWROK`/`RESETn`, MP reset interrupt, GFX-off status, and virtual FLR request bits.
- Timer interrupt code can program display timer counts, enable/disable/mask/status-ack/type/mode bits, and control the timer pulse width.
- Interrupt handling can use `PWR_IH_CONTROL` to configure maximum credits, display timer trigger masks, and clock gating.
- Power telemetry code can decode SVI0 current, voltage, and VID fields from the SVI0 registers.

## Risks
- Some fields occupy high bits, including `PWR_VIRT_RESET_REQ__PF_FLR_MASK` and `PWR_IH_CONTROL__PWR_IH_CLK_GATE_EN_MASK`; callers should use unsigned 32-bit values when composing them.
- `PWR_DISP_TIMER_CONTROL` and `PWR_DISP_TIMER2_CONTROL` have nearly identical layouts, so copy/paste errors can target the wrong timer register.
- Full-width scratch and discovery masks offer no range checking; consumers must know whether a register is writable, read-only, or firmware-owned.
- The bit layout is specific to SMUIO 10.0.2 and must match the offset header selected for the same ASIC generation.

## Test/Build Signals
- Compile-time signal is successful macro resolution in SMUIO 10.0.2 consumers.
- Runtime signal is correct decoding of MCM/package fields, stable reset control, display timer interrupt behavior, and plausible SVI0 telemetry on matching ASICs.
- This macro-only header has no direct unit tests; regressions usually show up as build breaks, incorrect field decoding, or hardware behavior failures during AMDGPU initialization and power-management tests.
