# Research: sources/linux/drivers/gpu/drm/sitronix/Makefile

## Purpose
Maps Sitronix Kconfig symbols to their corresponding DRM driver object files.

## Important APIs/data structures
The file uses kernel `obj-$(CONFIG_...)` build variables for `st7571.o`, `st7571-i2c.o`, `st7571-spi.o`, `st7586.o`, `st7735r.o`, and `st7920.o`.

## Control flow
When a config symbol is built-in or modular, Kbuild includes the matching object in the kernel image or module build.

## Dependencies
Depends on the symbols declared in the adjacent Kconfig file and the kernel DRM build system.

## Integration points
It is the compilation bridge between Kconfig and the C sources in this directory. ST7571 core and transport objects remain separate modules/objects.

## Risks
The file has no conditional grouping beyond Kconfig symbols, so missing symbol selection or namespace exports will show up at build or module-load time.

## Test/build signals
Successful `make M=drivers/gpu/drm/sitronix` or full kernel builds with the relevant configs confirm object selection.
