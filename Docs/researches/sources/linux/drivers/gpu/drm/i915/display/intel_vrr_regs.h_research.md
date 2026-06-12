# Research: sources/linux/drivers/gpu/drm/i915/display/intel_vrr_regs.h

## Purpose

`intel_vrr_regs.h` defines MMIO addresses and bitfields for variable refresh, trans-push, CMRR, adaptive-sync SDP timing, and DC balance registers.

## Important APIs/Data Structures

- Core VRR registers: `TRANS_VRR_CTL()`, `TRANS_VRR_VMAX()`, `TRANS_VRR_VMIN()`, `TRANS_VRR_FLIPLINE()`, `TRANS_VRR_STATUS()`, `TRANS_VRR_STATUS2()`, and `TRANS_VRR_VTOTAL_PREV()`.
- Control bits include `VRR_CTL_VRR_ENABLE`, `VRR_CTL_FLIP_LINE_EN`, `VRR_CTL_IGN_MAX_SHIFT`, `VRR_CTL_CMRR_ENABLE`, `VRR_CTL_DCB_ADJ_ENABLE`, `VRR_CTL_PIPELINE_FULL_OVERRIDE`, and guardband/pipeline-full fields.
- Push registers and bits: `TRANS_PUSH()`, `TRANS_PUSH_EN`, `TRANS_PUSH_SEND`, and `LNL_TRANS_PUSH_PSR_PR_EN`.
- Adaptive-sync SDP timing: `TRANS_VRR_VSYNC()` and `EMP_AS_SDP_TL()`.
- CMRR registers: `TRANS_CMRR_M_LO/HI()` and `TRANS_CMRR_N_LO/HI()`.
- DC balance registers include adjusted/final VMAX and flipline config/live register pairs plus `TRANS_ADAPTIVE_SYNC_DCB_CTL()`.

## Control Flow

There is no executable flow. The macros support implementation flow by selecting transcoder-specific registers and packing guardband, vmin/vmax, flipline, vsync, CMRR, push, and DCB values into hardware-defined fields.

## Dependencies

The file depends on `intel_display_reg_defs.h` for MMIO transcoder-selection macros and field helpers. It assumes the register layout is valid for platforms gated by implementation-side `HAS_VRR`, `HAS_CMRR`, `HAS_AS_SDP`, and display-version checks.

## Integration Points

`intel_vrr.c` consumes these definitions for all VRR programming and readout. PSR trans-push support uses `TRANS_PUSH` bits. DMC/DC balance logic uses the DCB register definitions in coordination with DMC event configuration.

## Risks

Some fields share control registers but have platform-specific meanings, such as pipeline-full versus Xe_LPD guardband. Live DCB registers expose counters and adjusted values; reading them without checking count fields can report invalid next-frame timing. The include guard closing comment uses `__INTEL_VRR_REGS__` while the macro is `__INTEL_VRR_REGS_H__`, which is harmless for compilation but can confuse audits.

## Test/Build Signals

Build catches unresolved MMIO helpers and field macros. Runtime signals include successful VRR enable/disable, status live-bit transitions, push-send clearing, AS SDP timing programming, CMRR register read/write on supported hardware, and DC balance live register behavior.
