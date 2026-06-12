# Research: sources/linux/drivers/staging/media/max96712/Makefile

## Purpose
This Makefile wires the MAX96712 staging media driver object into the kernel build when its Kconfig symbol is enabled.

## Important APIs/Data Structures
- `obj-$(CONFIG_VIDEO_MAX96712) += max96712.o` is the only build rule.

## Control Flow
The kernel build system expands the `obj-*` assignment based on `CONFIG_VIDEO_MAX96712`; built-in, module, or omitted behavior is determined by the Kconfig tristate value.

## Dependencies
It depends on Kbuild conventions and on the Kconfig symbol defined in the sibling Kconfig file. The object itself depends on the C source and media/I2C/regmap headers.

## Integration Points
This is the bridge between the Kconfig option and compiling `sources/linux/drivers/staging/media/max96712/max96712.c` into either vmlinux or `max96712.ko`.

## Risks
The file is intentionally simple. The main risk is symbol/name drift: if the Kconfig symbol or object name changes, the driver silently stops building.

## Test/Build Signals
A configured build with `CONFIG_VIDEO_MAX96712=y` should include `max96712.o`; with `m` it should emit `max96712.ko`; with unset it should skip the object.
