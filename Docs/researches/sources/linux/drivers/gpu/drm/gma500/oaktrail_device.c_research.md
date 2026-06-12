# Research: sources/linux/drivers/gpu/drm/gma500/oaktrail_device.c

## Purpose
Defines Oaktrail-specific chip operations for output initialization, backlight setup, suspend/resume register save/restore, display island power gating, register maps, and chip setup/teardown.

## Important APIs/Data Structures
The exported object is `oaktrail_chip_ops`. Internal helpers include `oaktrail_output_init()`, `oaktrail_set_brightness()`, `oaktrail_backlight_init()`, `oaktrail_save_display_registers()`, `oaktrail_restore_display_registers()`, `oaktrail_power_down()`, and `oaktrail_power_up()`. `oaktrail_regmap` maps generic pipe offsets to Oaktrail registers.

## Control Flow
Chip setup enables MSI, installs the Oaktrail register map, runs `mid_chip_setup()`, falls back to OpRegion/Intel BIOS parsing if no GCT exists, initializes GMBUS, and probes HDMI hardware. Output init creates LVDS if fuses say internal LVDS, initializes HDMI if present, and always attempts SDVO. Suspend saves display state and may shut down LVDS pipe/PLL; resume restores clocks, timings, planes, cursor, palette, HDMI, LVDS, overlay, and DPST state.

## Dependencies
Depends on MID BIOS, Intel BIOS, OpRegion via shared driver state, GMBUS, HDMI/LVDS init, VDC/OSPM registers, and power helpers.

## Integration Points
Selected by PCI IDs in `psb_drv.c`. Its hooks are called by driver load, modeset init, backlight init, and common power suspend/resume.

## Risks
Power-gating loops have no timeout. Register save/restore is broad and order-sensitive. If `gma_intel_setup_gmbus()` fails, setup ignores the return and continues.

## Test/Build Signals
Signals include Oaktrail PCI probe success, detected HDMI hardware logs when present, working LVDS backlight, and suspend/resume restoring panel contents without hangs in power-gate waits.
