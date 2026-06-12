# Research: sources/linux/drivers/clk/versatile/clk-vexpress-osc.c

## Purpose
This file implements a regmap-backed platform driver for Versatile Express oscillator devices that expose their current and programmable frequency through configuration registers.

## Important APIs/Data Structures
- `struct vexpress_osc` stores the regmap, `clk_hw`, and optional min/max rate bounds.
- `vexpress_osc_recalc_rate()`, `determine_rate()`, and `set_rate()` directly read/write register `0`.
- `vexpress_osc_probe()` initializes the regmap via `devm_regmap_init_vexpress_config()`, optionally reads `freq-range`, registers the clock, and installs an OF hardware provider.

## Control Flow
- Probe allocates state, binds the VExpress configuration regmap, reads optional bounds from DT, chooses a name from `clock-output-names` or `dev_name()`, then registers a root clock with no parents.
- Rate changes clamp in `determine_rate()` before writes reach hardware.

## Dependencies
- Depends on the Versatile Express configuration infrastructure, regmap, DT, and the common clock framework.

## Integration Points
- Exposes a single root clock provider to DT consumers on `arm,vexpress-osc` nodes.
- Uses `module_platform_driver()`, so it can be built as a module when enabled as `m`.

## Risks
- `set_rate()` trusts hardware to accept any clamped rate without readback verification.
- Only register offset `0` is used, so the interface assumes a very simple OSC register contract.

## Test/Build Signals
- Build success requires `CONFIG_CLK_VEXPRESS_OSC` and `VEXPRESS_CONFIG`.
- Runtime signals are successful probe and consistent rate readback after writes.
