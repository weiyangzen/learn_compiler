# Research: sources/linux/drivers/media/platform/aspeed/Makefile

## Purpose
This Makefile conditionally builds the Aspeed video engine driver object according to `CONFIG_VIDEO_ASPEED`.

## Important APIs/Data Structures
- `obj-$(CONFIG_VIDEO_ASPEED) += aspeed-video.o` links the driver when the Kconfig symbol is built-in or module.

## Control Flow
kbuild evaluates `CONFIG_VIDEO_ASPEED`. If disabled, no object is emitted from this directory. If built-in or modular, `aspeed-video.o` is compiled and linked into the kernel or module set.

## Dependencies
The Makefile depends on the sibling `aspeed-video.c` source file and on the Kconfig symbol defined in `sources/linux/drivers/media/platform/aspeed/Kconfig`.

## Integration Points
- Direct build integration point for the Aspeed platform media driver.
- Relies on the parent media platform Makefile to descend into this vendor directory.

## Risks
- A missing or renamed `aspeed-video.c` breaks builds when `CONFIG_VIDEO_ASPEED` is enabled.
- No aggregate object is used; adding companion source files would require changing this Makefile.

## Test/Build Signals
No build was run for this report. Expected build behavior is no object with `CONFIG_VIDEO_ASPEED=n` and `aspeed-video.o` or module content with `CONFIG_VIDEO_ASPEED=y/m`.
