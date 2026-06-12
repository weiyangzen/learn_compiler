# Research: sources/linux/drivers/gpu/drm/gma500/psb_intel_display.c

## Purpose
Implements Poulsbo CRTC mode programming, clock calculation, mode readback, CRTC creation, cursor initialization, and connector clone-mask helpers.

## Important APIs/Data Structures
Exports `psb_intel_helper_funcs`, `psb_clock_funcs`, `psb_intel_crtc_mode_get()`, `psb_intel_crtc_init()`, `psb_intel_get_crtc_from_pipe()`, and `gma_connector_clones()`. Uses `gma_limit_t`, `gma_clock_t`, `gma_crtc`, `psb_offset`, and `psb_intel_crtc_state`.

## Control Flow
Mode set detects the encoder type on the target CRTC, computes PLL settings through `gma_find_best_pll()`, programs LVDS port bits when needed, writes DPLL/timing/pipe/plane registers, calls `mode_set_base()`, and waits for vblank. Mode readback reconstructs a `drm_display_mode` from hardware or saved register cache. CRTC init allocates `gma_crtc`, initializes DRM CRTC/helper state, installs clock funcs, gamma, mappings, cursor state, and initial active flag.

## Dependencies
Depends on DRM modeset helpers, GEM cursor allocation, framebuffer helpers, power wrappers, and VDC register macros.

## Integration Points
Used by `psb_chip_ops` for Poulsbo CRTC helpers and clock functions. Shared helper functions are referenced by LVDS discovery and chip save/restore paths.

## Risks
Mode set returns 0 even after PLL failure, leaving callers without a hard error. Cursor stolen-memory allocation failure is tolerated but may remove hardware cursor support. Register programming order is hardware-sensitive.

## Test/Build Signals
Signals include successful CRTC creation per pipe, valid PLL programming for LVDS/SDVO, correct mode readback for preprogrammed LVDS panels, and working cursor disable/init.
