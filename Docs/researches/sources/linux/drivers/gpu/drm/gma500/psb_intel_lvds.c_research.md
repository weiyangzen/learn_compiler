# Research: sources/linux/drivers/gpu/drm/gma500/psb_intel_lvds.c

## Purpose
Implements the shared/Poulsbo LVDS connector and encoder path, including panel power, backlight control through PWM or I2C, mode validation/fixup, scaling, save/restore, properties, and panel mode discovery.

## Important APIs/Data Structures
Public APIs include `psb_intel_lvds_init()`, `psb_intel_lvds_set_brightness()`, `psb_intel_lvds_mode_valid()`, `psb_intel_lvds_mode_fixup()`, `psb_intel_lvds_destroy()`, `psb_intel_lvds_set_property()`, and exported connector helper/function tables. Private `psb_intel_lvds_priv` stores saved LVDS/panel/backlight registers and the backlight I2C bus.

## Control Flow
Init allocates encoder, connector, private data, DDC I2C, connector/encoder objects, properties, and a separate GPIOB backlight I2C bus. It selects a fixed panel mode from EDID preferred mode, VBT mode, or preprogrammed LVDS state. DPMS/power toggles `PP_CONTROL` and backlight. Mode fixup enforces pipe constraints and replaces requested timing with fixed panel timing. Property changes can trigger a mode reset or backlight update.

## Dependencies
Depends on DRM connector helpers, shared I2C, DDC helper, power wrappers, Intel BIOS/VBT fields, and VDC registers.

## Integration Points
Called by Poulsbo output init and reused by Oaktrail LVDS for connector funcs/helper funcs and mode fixup. Backlight setup in `psb_device.c` calls `psb_intel_lvds_set_brightness()`.

## Risks
Power wait loops have no timeout. Destroy assumes `connector->ddc` is a `gma_i2c_chan`, which is true for PSB but not necessarily for reused connector funcs. Backlight path can BUG if max PWM is zero.

## Test/Build Signals
Signals include DDC mode detection, VBT/preprogrammed fallback, scaling property changes, backlight property changes, and suspend/resume restoring LVDS state.
