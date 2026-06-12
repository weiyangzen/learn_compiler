# Research: sources/linux/drivers/gpu/drm/imx/dc/dc-fg.c

## Purpose
This file implements the Frame Generator component, responsible for display timing, frame/line counters, stream overlay mode, shadow-load token generation, FIFO status, and display clock control.

## Important APIs/Data Structures
- `struct dc_fg` from `dc-de.h` stores device, regmap, and display clock.
- Public APIs program modes, enable/disable output, trigger shadow load, read frame/line index, check FIFO/sync state, manage clocks, validate clock rates, and initialize defaults.
- Register definitions cover horizontal/vertical timing, kick positions, primary/safety areas, display mode, enable, shadow load, timestamp, and channel status.

## Control Flow
Bind maps the MMIO resource, creates a regmap, obtains the display clock, derives the display index, and stores the frame generator. Runtime init enables shadowing, disables side-by-side sync, selects secondary-on-top display mode, and configures panic mode. CRTC enable programs timing from `drm_display_mode`, sets kick positions and clock rate, enables the clock, triggers shadow load, and starts frame generation. CRTC disable stops generation and disables the clock.

## Dependencies
- Linux clock, component, platform, regmap, jiffies, and units helpers.
- DRM display mode structures and mode-status values.
- Local DC display-engine and driver headers.

## Integration Points
- CRTC vblank uses the frame index as the vblank counter.
- Mode validation uses `clk_round_rate()` and maximum clock constants.
- Safety/content stream synchronization diagnostics read frame generator status.

## Risks
- Clock rate must round exactly to the requested mode clock; otherwise modes are rejected.
- Timing register macros subtract one from totals/sync widths, so invalid modes could underflow if not validated earlier.
- `dc_fg_wait_for_secondary_syncup()` can time out and only reports through CRTC logging.

## Test/Build Signals
- Mode validation reports `MODE_NOCLOCK` or `MODE_CLOCK_HIGH`.
- Runtime display enable exposes clock-set failures and sync/FIFO error logs.
