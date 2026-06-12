# Research: sources/linux/drivers/video/fbdev/mb862xx/Makefile

## Purpose
This Makefile defines how the Fujitsu MB862xx framebuffer driver objects are built.

## Important APIs/Data Structures
It builds `mb862xxfb.o` when `CONFIG_FB_MB862XX` is enabled. The composite object always includes `mb862xxfbdrv.o` and `mb862xxfb_accel.o`, and conditionally includes `mb862xx-i2c.o` when `CONFIG_FB_MB862XX_I2C` is enabled.

## Control Flow
There is no runtime flow. Kbuild evaluates configuration symbols and links the selected objects into the driver module or built-in object.

## Dependencies
It depends on Kbuild variables and the MB862xx Kconfig symbols defined elsewhere in the fbdev tree.

## Integration Points
This file ties the core probe/mode-setting driver, acceleration support, and optional I2C adapter into one logical `mb862xxfb` driver.

## Risks
If optional symbols are misconfigured, I2C support may silently be omitted while core framebuffer support still builds. Acceleration is always linked with the core object.

## Test/Build Signals
Build signals are the presence of `mb862xxfbdrv.o` and `mb862xxfb_accel.o` under `CONFIG_FB_MB862XX`, plus inclusion of `mb862xx-i2c.o` only under `CONFIG_FB_MB862XX_I2C`.
