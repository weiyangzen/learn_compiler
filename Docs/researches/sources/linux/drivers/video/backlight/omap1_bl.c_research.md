# Research: sources/linux/drivers/video/backlight/omap1_bl.c

## Purpose
`omap1_bl.c` controls the OMAP1 LCD backlight through SoC-specific PWL and PWL_CLK registers. It exposes a raw 0 to 255 brightness backlight.

## Important APIs/Data Structures
`struct omap_backlight` stores current intensity, powered/enabled state, and backlight device. `omapbl_ops` implements update/get. Inline helpers write brightness and enable bits to OMAP registers.

## Control Flow
Probe allocates state, registers a raw backlight, initializes max brightness and default intensity from platform data or defaults, and applies it. Updates compute whether the backlight should be enabled based on brightness and blanking state, write intensity, and toggle the enable register. Suspend disables hardware while preserving state; resume reapplies brightness.

## Dependencies
It depends on OMAP1 hardware register helpers, platform devices, PM sleep, and the backlight class.

## Integration Points
It binds as a platform driver named `omap-bl`. Board code supplies any platform data and the SoC register definitions provide the actual hardware access.

## Risks
Direct SoC register writes are OMAP1-specific. The cached enable/intensity state can differ from hardware if other code writes the same registers. Blanking state and suspend can force hardware off despite nonzero requested brightness.

## Test/Build Signals
Build requires OMAP1 platform headers and backlight support. Runtime signals include backlight class creation, PWL register writes, correct blanking behavior, and suspend/resume restoration.
