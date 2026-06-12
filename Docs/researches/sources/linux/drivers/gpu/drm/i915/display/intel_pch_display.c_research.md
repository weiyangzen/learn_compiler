# Research: sources/linux/drivers/gpu/drm/i915/display/intel_pch_display.c

## Purpose
This file implements south-display/PCH transcoder support for Ironlake-era and LynxPoint-era platforms, including FDI sequencing, PCH DPLL selection, transcoder timings, DP transcoder control, and PCH state readout/sanitization.

## Important APIs/Data Structures
Public APIs include `intel_has_pch_trancoder()`, `intel_crtc_pch_transcoder()`, `ilk_pch_pre_enable()`, `ilk_pch_enable()`, `ilk_pch_disable()`, `ilk_pch_post_disable()`, `ilk_pch_get_config()`, `lpt_pch_enable()`, `lpt_pch_disable()`, `lpt_pch_get_config()`, `intel_pch_transcoder_get_m1_n1()`, `intel_pch_transcoder_get_m2_n2()`, and `intel_pch_sanitize()`. It operates on `struct intel_atomic_state`, `struct intel_crtc`, `struct intel_crtc_state`, DPLL objects, and link M/N data.

## Control Flow
IBX/CPT enable first prepares FDI PLLs, asserts the PCH transcoder is off, trains FDI, selects/enables PCH DPLLs, writes DP M/N and timings, programs TRANS_DP_CTL when needed, and enables the PCH transcoder. Disable shuts down FDI first, then disables the PCH transcoder, DP control, DPLL select, FDI PLL, and DPLL. LPT uses iCLKIP programming, shared PIPE_A PCH transcoder timing, and LPT-specific enable/disable. Config readout checks transcoder enable, reads FDI lanes/M/N, determines DPLL or iCLKIP clock, and marks `has_pch_encoder`.

## Dependencies
The file depends on PCH/LVDS/CRT/SDVO/DP registers, DPLL, FDI, PPS lock assertions, PCH refclk helpers, Intel display register access, and PCH type macros.

## Integration Points
It is called from platform modeset enable/disable and hardware readout paths for PCH-connected outputs. Modeset setup calls `intel_pch_sanitize()` to clean IBX inactive port transcoder selects.

## Risks
FDI, DPLL, transcoder, and port sequencing is order-sensitive. IBX inactive port transcoder select bits can trip disabled-port assertions unless sanitized. LPT uses a single PCH transcoder and iCLKIP clock, so wrong pipe/transcoder mapping breaks PCH outputs.

## Test/Build Signals
Runtime signals include failed transcoder enable/disable errors, PCH port assertion warnings, DPLL active WARNs during readout, and config mismatches in modeset verification. Platform tests should cover IBX, CPT/PPT, LPT-H/LP, DP, HDMI/SDVO/LVDS, and analog FDI paths.
