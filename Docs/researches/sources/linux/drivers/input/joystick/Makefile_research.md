# Research: sources/linux/drivers/input/joystick/Makefile

## Purpose

This Makefile maps joystick Kconfig symbols to driver objects and subdirectories for the Linux input joystick driver collection.

## Important APIs/Data Structures

- Each `obj-$(CONFIG_JOYSTICK_*) += ...` line links a driver object when its config is enabled.
- Gameport protocol drivers include `a3d.o`, `analog.o`, `adi.o`, and related legacy protocol objects.
- Bus-specific drivers include I2C objects like `qwiic-joystick.o` and `adafruit-seesaw.o`, SPI object `psxpad-spi.o`, USB object `xpad.o`, parport objects, and platform-specific objects.
- `obj-$(CONFIG_JOYSTICK_IFORCE) += iforce/` delegates to a subdirectory.

## Control Flow

Kbuild evaluates the configured symbols and builds only selected objects. Built-in selections are linked into the kernel; module selections generate modules named after the object files unless grouped by subdirectories. The Makefile has no runtime control flow but is the authoritative build mapping for the Kconfig menu.

## Dependencies

The file depends on `joystick/Kconfig` symbols and on each source file's C-level includes. It also relies on parent Kbuild files to descend into `drivers/input/joystick`.

## Integration Points

The Makefile connects configuration choices to concrete drivers that register input devices or bus protocol drivers. For the listed work item, it maps `CONFIG_JOYSTICK_A3D` to `a3d.o` and `CONFIG_JOYSTICK_SEESAW` to `adafruit-seesaw.o`.

## Risks

Missing or incorrect object mappings create selectable but unbuilt drivers, or build drivers under the wrong config. Module names and Kconfig help text should remain aligned with object names. Formatting inconsistencies are low risk functionally but can obscure review of added mappings.

## Test/Build Signals

Build signals include `make drivers/input/joystick/` compiling only selected drivers. Enabling `CONFIG_JOYSTICK_A3D=m` should produce `a3d.ko`, and enabling `CONFIG_JOYSTICK_SEESAW=m` should produce `adafruit-seesaw.ko`.
