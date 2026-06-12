# Research: sources/linux/drivers/gpu/drm/i915/display/intel_combo_phy.h

## Purpose
`intel_combo_phy.h` declares the public combo PHY initialization and lane-power interface for i915 display code.

## Important APIs/Data Structures
- `intel_combo_phy_init(struct intel_display *display)` initializes all combo PHYs on a display.
- `intel_combo_phy_uninit(struct intel_display *display)` tears down combo PHY initialization.
- `intel_combo_phy_power_up_lanes(struct intel_display *display, enum phy phy, bool is_dsi, int lane_count, bool lane_reversal)` configures lane power state.
- Forward declares `enum phy` and `struct intel_display`.

## Control Flow
- Display init code calls init before port use.
- Encoder/port enable paths call lane power setup with the selected PHY, protocol type, lane count, and lane reversal.
- Display teardown or power-down paths call uninit.

## Dependencies
- Includes `<linux/types.h>` for `bool`.
- Implementation depends on combo PHY register definitions and display MMIO helpers.

## Integration Points
- Used by DDI/DSI/display power code that needs common PHY setup without exposing register details.
- Lane power setup must align with port training and lane mapping code outside this file.

## Risks
- API does not validate platform suitability in the header; callers must pass real combo PHYs.
- Passing inconsistent `is_dsi`, lane count, or reversal values can program an invalid lane power mask.

## Test/Build Signals
- Compile failures catch signature changes.
- Runtime coverage should verify the init/uninit order and lane programming on each supported platform.
