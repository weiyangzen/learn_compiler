# Research: sources/linux/drivers/media/platform/sunxi/sun8i-rotate/Makefile

## Purpose
This Makefile builds the Allwinner DE2 rotate mem2mem driver.

## Important APIs/Data Structures
`sun8i-rotate-y` aggregates `sun8i_rotate.o` and `sun8i_formats.o`. `obj-$(CONFIG_VIDEO_SUN8I_ROTATE)` selects the final object.

## Control Flow
When the Kconfig symbol is enabled, Kbuild compiles the hardware/control implementation and the format table implementation, then links them into the composite object.

## Dependencies
It depends on `sun8i_rotate.c`, `sun8i_formats.c`, and shared headers `sun8i-rotate.h` and `sun8i-formats.h`.

## Integration Points
The format object exports helpers used by the rotate implementation for format lookup and enumeration.

## Risks
Removing `sun8i_formats.o` causes unresolved references to `rotate_find_format` and `rotate_enum_fmt`.

## Test/Build Signals
Successful link of `sun8i-rotate.o` under `CONFIG_VIDEO_SUN8I_ROTATE` is the primary signal.
