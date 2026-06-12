# Research: sources/linux/drivers/gpu/drm/amd/display/dc/hwss/dce/dce_hwseq.c

## Purpose
This source implements common DCE hardware sequencer helpers for front-end clock enable, pipe update locking, blender mode selection, clock-gating/power-up handling, CRTC clock-source selection, and LUT eligibility.

## Important APIs/Data Structures
Public functions are `dce_enable_fe_clock`, `dce_pipe_control_lock`, `dce60_pipe_control_lock` under SI builds, `dce_set_blender_mode`, `dce_clock_gating_power_up`, `dce_crtc_switch_to_clk_src`, and `dce_use_lut`. It operates on `struct dce_hwseq`, `struct dc`, `struct pipe_ctx`, `struct clock_source`, and `enum blnd_mode`.

## Control Flow
Front-end clock enable directly writes `DCFE_CLOCK_ENABLE`. Pipe locking skips locks when the timing generator is blanked, then updates DCP/SCL/BLND lock fields and optionally retriggers CRTC hblank on unlock for a workaround. Blender mode maps `BLND_MODE_CURRENT_PIPE`, `BLND_MODE_OTHER_PIPE`, and `BLND_MODE_BLENDING` to feedthrough, alpha, blend, and multiplied-mode fields. Power-up either calls placeholder light-sleep helpers or disables SRAM shutdown and enables underlay clock. Clock source selection chooses DP DTO, combo PHY PLL, or legacy PLL register fields based on `clock_source` ids. LUT use is limited to ARGB8888/ABGR8888.

## Dependencies
It includes `dce_hwseq.h`, `reg_helper.h`, `hw_sequencer_private.h`, and `core_types.h`. It depends on register helper macros and timing-generator function pointers reachable through `pipe_ctx`.

## Integration Points
Generation-specific HWSS constructors install these helpers directly or through inherited DCE sequencer function tables. The clock-source function integrates with display clock programming. The pipe lock function coordinates atomic updates across DCP, scaler, and blender blocks.

## Risks
Pipe control lock depends on TG blank state and register mask availability; unsupported `BLND_BLND_V_UPDATE_LOCK` is handled through mask checks. The light-sleep helpers are TODO stubs. Unknown clock source ids only log errors, so callers must validate clock sources. Register write ordering during lock/unlock can affect visible update tearing.

## Test/Build Signals
Build should cover both normal and `CONFIG_DRM_AMD_DC_SI` paths. Runtime signals include clean pipe update locking/unlocking, correct blender composition modes, correct pixel clock source selection, no underlay/front-end clock issues after power-up, and LUT use only on supported 8-bit formats.
