# Research: sources/linux/drivers/gpu/drm/i915/display/intel_psr_regs.h

## Purpose

`intel_psr_regs.h` defines MMIO register addresses and bitfields for PSR1, PSR2 selective update, Panel Replay-related ALPM controls, early transport, source status, events, manual tracking, and port-level ALPM programming.

## Important APIs/data structures

- Register selectors include `TRANS_EXITLINE()`, `EDP_PSR_CTL()`, `TRANS_PSR_IMR()`, `TRANS_PSR_IIR()`, `EDP_PSR_AUX_CTL()`, `EDP_PSR_AUX_DATA()`, `EDP_PSR_STATUS()`, `EDP_PSR_PERF_CNT()`, `EDP_PSR_DEBUG()`, `EDP_PSR2_CTL()`, `PSR_EVENT()`, `EDP_PSR2_STATUS()`, `PSR2_SU_STATUS()`, `PSR2_MAN_TRK_CTL()`, `LNL_SFF_CTL()`, `LNL_CFF_CTL()`, `PIPE_SRCSZ_ERLY_TPT()`, `PR_ALPM_CTL()`, `ALPM_CTL()`, `ALPM_CTL2()`, `PORT_ALPM_CTL()`, and `PORT_ALPM_LFPS_CTL()`.
- Bitfield macros encode enable bits, wake-time values, idle-frame counts, PSR status states, event flags, selective-update frame counts, early-transport dimensions, manual tracking regions, ALPM wake/sleep timing, and LFPS timing.
- The header uses `_MMIO_TRANS2`, `_MMIO_TRANS`, `_MMIO_PIPE`, and `_MMIO_PORT` helpers from display register definitions.

## Control flow

This file has no executable control flow. `intel_psr.c` and related ALPM code compose register values with these macros during PSR/Panel Replay enable, disable, status reporting, interrupt masking, selective-fetch programming, and low-power link setup.

## Dependencies

- Includes `intel_display_reg_defs.h` for MMIO and register-field helpers.
- Includes `intel_dp_aux_regs.h` for AUX control bit masks reused in PSR AUX programming.
- Assumes transcoder, pipe, and port enums supplied by the wider i915 display code.

## Integration points

- PSR source enable/disable paths use control, debug, status, perf, interrupt, and event registers.
- Selective fetch uses `PSR2_MAN_TRK_CTL`, `PSR2_SU_STATUS`, `LNL_SFF_CTL`, `LNL_CFF_CTL`, and `PIPE_SRCSZ_ERLY_TPT`.
- ALPM and Panel Replay paths use `PR_ALPM_CTL`, `ALPM_CTL`, `ALPM_CTL2`, and port-level ALPM/LFPS controls.
- Debugfs status reporting decodes status/performance registers using these masks.

## Risks

- Register layouts differ by display generation; using the wrong macro or bitfield for a platform can program reserved or differently interpreted bits.
- Some macros have generation-specific naming such as TGL, LNL, and ADLP variants; call sites must choose them carefully.
- Manual tracking region fields use different encodings on ADL-P/display 14+ versus older platforms.

## Test/build signals

- Compile-time signals include successful expansion of register macros and field helpers in PSR/ALPM code.
- Runtime signals include correct PSR entry/exit, interrupt reporting, selective update rectangles, debugfs status values, and absence of MMIO warnings on supported platforms.
