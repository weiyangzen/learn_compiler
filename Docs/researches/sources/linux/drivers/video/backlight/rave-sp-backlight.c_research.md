# Research: sources/linux/drivers/video/backlight/rave-sp-backlight.c

## Purpose
This file implements a backlight driver for Zodiac Inflight Innovations RAVE SP devices. It translates backlight brightness into an MFD command sent to the RAVE SP controller.

## Important APIs and Data Structures
The driver uses static `struct backlight_properties rave_sp_backlight_props` with platform type, maximum brightness 100, and default brightness 50. `rave_sp_backlight_update_status()` builds a five-byte command using `RAVE_SP_CMD_SET_BACKLIGHT` and `RAVE_SP_BACKLIGHT_LCD_EN`.

Backlight operations are registered with `rave_sp_backlight_ops`, using `BL_CORE_SUSPENDRESUME`.

## Control Flow
Probe registers a devm-managed backlight device and passes the parent MFD `struct rave_sp` pointer as driver data. If the device-tree node has no phandle, probe immediately calls `backlight_update_status()` to put hardware in the default state. If a phandle exists, another display device is expected to manage status changes.

`rave_sp_backlight_update_status()` reads power and brightness. Power-off maps intensity to zero; power-on sends the requested brightness with the LCD-enable bit set when nonzero.

## Dependencies
The driver depends on the RAVE SP MFD API, specifically `rave_sp_exec()`, the backlight core, platform device probing, OF matching, and module device table support. It matches `zii,rave-sp-backlight`.

## Integration Points
It integrates beneath the RAVE SP MFD parent and above display consumers through `/sys/class/backlight`. The phandle check is the key integration policy for deciding whether probe should touch hardware immediately.

## Risks
Brightness is stored in a `u8` and max brightness is 100, so range is safe as long as properties stay unchanged. The driver does not inspect framebuffer blank or suspended flags directly, relying on backlight core behavior. Communication failures are returned from `rave_sp_exec()` and should propagate to sysfs/backlight callers.

## Test and Build Signals
Build with RAVE SP MFD and backlight support. Runtime signals include successful OF match, backlight registration, correct command bytes for brightness zero/nonzero, behavior difference for phandle versus no phandle, and proper command failure propagation.
