# Research: sources/linux/drivers/gpu/drm/gma500/psb_device.c

## Purpose
Defines Poulsbo-specific chip operations: output init, backlight setup, clock-gating init, display register save/restore, register map, and chip setup/teardown.

## Important APIs/Data Structures
The exported object is `psb_chip_ops`; the header exposes `psb_clock_funcs` from the display file. Internal helpers include `psb_output_init()`, `psb_backlight_setup()`, `psb_init_pm()`, `psb_save_display_registers()`, `psb_restore_display_registers()`, `psb_chip_setup()`, and `psb_chip_teardown()`.

## Control Flow
Chip setup installs `psb_regmap`, determines core frequency, sets up GMBUS, initializes OpRegion, and parses Intel BIOS. Output init creates LVDS and SDVO outputs. Backlight setup uses VBT LVDS backlight data to program `BLC_PWM_CTL`, then sets full brightness. Suspend save stores watermark registers and delegates active CRTC/connector save callbacks; restore reverses this under modeset locks.

## Dependencies
Depends on DRM mode helpers, Intel BIOS parsing, GMBUS, OpRegion, shared LVDS/SDVO init, and VDC/SGX register macros.

## Integration Points
Selected by Poulsbo PCI IDs in `psb_drv.c`. Its callbacks are used by common driver load, power management, modeset init, and backlight init.

## Risks
Backlight setup fails if VBT backlight info is absent. `psb_power_down()` and `psb_power_up()` are no-ops, so common PM relies mostly on PCI state and register save/restore for this chip. Chip teardown only tears down GMBUS; BIOS destroy is done later by common unload.

## Test/Build Signals
Signals include successful probe on Poulsbo IDs, LVDS/SDVO connector creation, valid VBT backlight setup, and suspend/resume restoring CRTC and connector state.
